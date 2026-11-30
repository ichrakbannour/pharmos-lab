# PHARM'OS — Addendum de provenance EXT03 et clarification des versions de consultation EXT02–EXT06

**Date :** 30/11/2026  
**Périmètre :** contrôle de l'archive complète `PHARMOS_SOURCE_EXPORT_20261127(1).zip` et des documents publiés dans `02_EXTENSIONS/`.  
**Nature :** provenance documentaire, hiérarchie des versions et prévention des confusions. Aucun arbitrage PO nouveau, aucun changement de statut D/R, aucun code, test, migration ou GO technique.

## 1. Intégrité de l'archive

Archive complète : 47 582 269 octets, 1 917 entrées ZIP.  
SHA-256 : `9efbd14b4449d11a08b8ddd87efb170496c3275800763a96b6959b6cdea4c3ef`.

Cette archive est distincte du miroir de 42 fichiers `EXPORT_SOURCES_AUDIT_PHARMOS_20261127.zip` déjà publié dans `07_SOURCES_ORIGINALES/`. Le miroir de 42 fichiers n'est pas l'inventaire exhaustif des versions EXT02–EXT06.

## 2. EXT03 — provenance retrouvée et hiérarchie à respecter

Les sources EXT03 présentes dans l'archive complète sont :

| Fichier source | Taille | SHA-256 | Lecture documentaire |
|---|---:|---|---|
| `docs/EXT03_ORDONNANCES_PRESCRIPTEURS.md` | 62 648 o | `c253b1ecf56123dd2cba255d707b132425fe9839a619fd970888d2d74ec1b0df` | v1.0, proposition du 03/11 |
| `docs/EXT03_ORDONNANCES_PRESCRIPTEURS_v1.0.1.md` | 64 988 o | `d00968edb503390df9d1bb59734f9273d153c56be5aa89ce882a37eb438a2187` | annotation d'harmonisation du 10/11 |
| `docs/EXT03_ORDONNANCES_PRESCRIPTEURS_v1.0.2.md` | 68 056 o | `26c8a6c83242d9aa61db08ca2fb88b6a5e82ce1c1fd698a10d098bea1b07ae57` | correctif documentaire ciblé du 10/11 |
| `docs/EXT03_ORDONNANCES_PRESCRIPTEURS_v1.1.md` | 107 433 o | `f1bddd6f9c2fd2274ac3fc5e6bda6c89d6945b4c1a72cda0c5c95e724001cd43` | révision après audit, soumise à validation définitive |
| `docs/archives/AUDIT_EXT03_v1.1/EXT03_ORDONNANCES_PRESCRIPTEURS_v1.1.md` | même version d'archive d'audit | à ne pas traiter comme une décision PO | copie de travail de l'audit EXT03 v1.1 |

La branche de travail publie `02_EXTENSIONS/EXT03_ORDONNANCES_PRESCRIPTEURS.md` (Git blob `928b789a5094e6ba85ae7d5c2f48a1d21870d2e6`) comme copie de consultation réconciliée. Son en-tête indique encore « Version 1.0 (proposition) » alors que son contenu a été actualisé pour intégrer des clarifications postérieures : D37 option B / INC-06, exclusion du tiers payant CNAM/mutuelles en V1, et primauté de la matrice PO sur D40. Il ne faut donc ni la présenter comme une reproduction de la source v1.0, ni la rebaptiser automatiquement v1.1 : l'identité et l'historique exacts de cette copie doivent être documentés par version contrôlée.

L'addendum déjà publié `EXT03_ADDENDUM_RECONCILIATION_V1_1_MATRICE_PO_V1_3_5_20261129.md` est le pont de lecture entre la proposition, les sources d'audit et la matrice PO. Il ne transforme pas EXT03 v1.1 en arbitrage global. Les décisions D27–D36 et D38–D39 restent proposées selon la matrice courante ; D37 et D40 doivent être lus selon leurs arbitrages PO. Les exigences réglementaires restent ouvertes.

**Conclusion EXT03 :** provenance de la famille de versions retrouvée ; l'écart de statut/en-tête de la copie de consultation est une anomalie documentaire à corriger lors d'une révision versionnée, pas une raison de remplacer le texte ni de promouvoir la v1.1 d'audit au rang de décision PO.

## 3. Registre consolidé des sources de référence EXT02–EXT06

| Extension | Source archive la plus récente identifiée | SHA-256 source | Copie(s) actuellement présentes sur la branche | Hiérarchie de lecture |
|---|---|---|---|---|
| EXT02 | `EXT02_RH_TEAM_MANAGEMENT_v1.0.6.md` (94 301 o) | `f25e7e5a4af283b5e5ed89cc8dd24586ae3bb415124fb553487526adca0603c0` | `EXT02_RH_TEAM_MANAGEMENT.md` | Copie de consultation enrichie par intégration sélective QPF ; QPF-19 et D17–D26 restent ouverts/proposés selon la matrice |
| EXT03 | `EXT03_ORDONNANCES_PRESCRIPTEURS_v1.1.md` (107 433 o), plus v1.0.2 | `f1bddd6f9c2fd2274ac3fc5e6bda6c89d6945b4c1a72cda0c5c95e724001cd43` | `EXT03_ORDONNANCES_PRESCRIPTEURS.md` | Copie de consultation réconciliée ; l'audit v1.1 n'est pas une validation PO globale |
| EXT04 | `EXT04_CNAM_CONVENTIONS_ASSURANCES.md` v1.0 (78 637 o) | `eb1993be0b5ccc1c7dd21bdf8ac11f83cdbde2b62972e0484ca7f067451846fe` | `EXT04_CNAM_CONVENTIONS_ASSURANCES.md` | Copie actualisée par option B ; R23–R33 ouverts, aucun tiers payant CNAM/mutuelle activé en V1 |
| EXT05 | `EXT05_ANNULATIONS_RETOURS_DELEGATIONS_v1.0.7.md` (94 849 o) | `8463d88484ca3dd9787236bd27aacfe6aea06fbb05c55ffabc66fb2cce577e96` | `EXT05_ANNULATIONS_RETOURS_DELEGATIONS.md` | Copie condensée/réconciliée ; D61/D66 caduques, D74/D75 et décision PO du 20/11 prévalent |
| EXT06 | `EXT06_CATALOGUE_GOUVERNANCE_FINANCE_v1.1.6.md` (215 399 o) | `7322bae07aafacd006980d35ae1370f9c71e8659061330aeea36dcaf0be34b88` | `EXT06_CATALOGUE_GOUVERNANCE_FINANCE (1).md` et `EXT06_CATALOGUE_GOUVERNANCE_FINANCE_v1.1.md` | La copie `(1)` est la base de consultation v1.0 réconciliée ; le fichier v1.1 est une version historique plus ancienne que la source v1.1.6. L'addendum v1.1.6 reste indispensable pour les détails de conception omis et les statuts D72–D86 courants |

Les SHA-256 de ce tableau portent sur les octets extraits de l'archive. Les identifiants Git blob affichés ailleurs sont des empreintes Git différentes : ne pas les comparer comme s'il s'agissait du même algorithme.

## 4. Anomalies de nommage et de version à ne pas propager

1. **EXT03 :** en-tête « v1.0 (proposition) » sur une copie de consultation contenant des mises à jour ultérieures. Étiqueter cette copie comme « v1.0 source » serait inexact ; lui attribuer v1.1 sans contrôler l'historique serait tout aussi injustifié.
2. **EXT06 :** deux fichiers de consultation coexistent sous des noms ambigus. Le suffixe `(1)` est un artefact de nommage, pas un numéro de version. Le fichier `_v1.1.md` n'est pas la source la plus récente : l'archive contient la v1.1.6. Ne pas supprimer ni remplacer l'un des deux sans décision de rangement versionnée.
3. **EXT02/EXT04/EXT05 :** les copies publiées sont des documents dérivés et réconciliés ; les sources historiques gardent leur valeur de provenance mais ne doivent pas réactiver des propositions ou formulations supersédées.
4. Les suites de tests, schémas, permissions, workflows et plans de lots contenus dans les extensions sont des spécifications documentaires. Leur présence ne prouve ni implémentation, ni test exécuté, ni autorisation de développement.

## 5. Règle de priorité documentaire

Pour toute lecture opérationnelle actuelle :

1. décisions écrites du PO et matrice D1–D86 courante ;
2. clarifications PO datées postérieures et addenda de réconciliation publiés ;
3. copies EXT02–EXT06 de consultation dans `02_EXTENSIONS/`, lues avec leurs addenda ;
4. sources originales archivées, utilisées pour retrouver le détail et l'historique, sans réactiver les décisions ou propositions supersédées ;
5. rapports d'audit et plans de tests, qui ne sont pas des validations réglementaires ni des preuves d'exécution.

Aucun écart documentaire ne doit être « corrigé » par inférence : si le contenu ne permet pas de trancher, le point reste ouvert et est remonté au PO seulement s'il exige réellement son arbitrage.

## 6. Actions documentaires restantes

| Action | Traitement |
|---|---|
| EXT03 — établir une version de consultation correctement identifiée, avec historique des ajouts postérieurs | Révision documentaire contrôlée ultérieure ; conserver la source v1.0 et l'audit v1.1 sans les écraser |
| EXT06 — clarifier les deux noms de fichiers et indexer la source v1.1.6 | Ne pas supprimer/renommer sans commit dédié et vérification de tous les liens |
| EXT02/EXT04/EXT05 — conserver les addenda existants comme ponts de provenance | Pas de nouvelle réécriture fonctionnelle ; contrôler les liens et renvois |
| EXT02 — QPF-19, alertes et données non spécifiées | Rester ouvert ; ne pas inventer permission, table ou colonnes |
| EXT04 — convention CNAM et règles de paiement | R23–R33 ouverts ; aucun flux CNAM/mutuelle V1 |
| EXT06 — ARB-01, R46 et détails M20 | Moteur non choisi ; aucun prototype ou implémentation autorisé |

**Conclusion :** la provenance des cinq extensions est désormais cartographiée au niveau des familles de versions. Le principal risque documentaire résiduel n'est pas l'absence des sources, mais la coexistence de copies de consultation réconciliées, de versions historiques et d'addenda, avec des en-têtes ou noms parfois ambigus. La correction doit rester versionnée et conservatrice. Aucun statut D/R, aucun GO, aucune autorisation technique ou réglementaire n'est modifié par cet addendum.
