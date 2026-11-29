# PHARM'OS — Audit documentaire global v0.48
**Date :** 29/11/2026  
**Périmètre :** rapprochement du registre des points ouverts v1.2.1 (04/11/2026) avec la matrice PO D1–D86 v1.3.5, les addenda PO des 27–28/11/2026 et l'état documentaire de l'architecture.  
**Statut :** audit documentaire uniquement ; aucune validation technique, réglementaire ou fonctionnelle.

## 1. Conclusion exécutive

Le registre v1.2.1 reste une photographie historique utile, mais ne doit plus être utilisé comme tableau courant des décisions et arbitrages. Sa synthèse historique comptait 90 points : R1–R55 (55), PD-01 à PD-08 (8), ARB-01 à ARB-14 (14, dont ARB-02 fermé), PT-01 à PT-13 (13). Il indiquait 89 points ouverts et un fermé à sa date de rédaction.

Le rapprochement des sources plus récentes établit notamment :
- D3 reste arbitrée : une base physiquement distincte par pharmacie, en SaaS comme en On-Premises ; aucun moteur n'est choisi.
- D6, D37 et D44 sont désormais arbitrées par l'option B du 27/11/2026. Le périmètre v1 est limité au remboursement par l'assuré et aux conventions privées ; aucune convention n'est active par défaut ; tiers payant CNAM/mutuelles exclu de la v1.
- D40 est arbitrée dans les versions PO ultérieures ; le registre v1.2.1 ne reflète pas cet état postérieur.
- D2 et D15 restent à réexaminer ; ARB-01 reste ouvert ; le moteur de base n'est pas choisi.
- Les contrats de sécurité et d'isolation précisés le 28/11 sont des exigences à prouver, pas des fonctionnalités déclarées réalisées.
- PR-0 STOCK reste NON VALIDÉ, la phase 2 SUSPENDUE et la migration 0022 NON CRÉÉE.

Une incohérence documentaire reste à corriger dans une future révision autorisée de la matrice : INC-06 est déclaré clos côté arbitrage de périmètre, alors que le §9 de la matrice v1.3.5 continue de lister ARB-03 parmi les arbitrages ouverts (voir §4.3). Le présent audit la signale sans modifier la matrice ni réinterpréter un arbitrage du PO.

## 2. Hiérarchie des sources appliquée

1. Décisions PO et matrice D1–D86 v1.3.5 pour les statuts des décisions.
2. Addenda PO datés des 27 et 28/11/2026 pour les clarifications qu'ils tranchent explicitement.
3. Décisions et plans PO P84/P86/P87/P88/P92 pour le périmètre STOCK et ses portes.
4. Conception v1.2.1, extensions et registre v1.2.1 pour le détail historique et les propositions, sous réserve des sources plus récentes.
5. Rapports d'audit pour les constats et preuves, sans pouvoir modifier une décision PO.

Aucune proposition historique n'est promue en décision par le présent audit.

## 3. Réconciliation des décisions D1–D86

La matrice PO v1.3.5 indique : **20 arbitrées, 61 proposées, 3 à réexaminer, 2 caduques** (86 au total).

| Sujet | État courant retenu | Effet sur le registre v1.2.1 |
|---|---|---|
| D2 — hébergement | À RÉEXAMINER | Ne pas présenter l'ancienne recommandation Cloudflare comme architecture couvrant les deux modes. |
| D3 — isolation | ARBITRÉE | Base physiquement distincte par pharmacie, dans les deux modes ; serveur partagé possible ; ne choisit pas le moteur. |
| D6 — tiers payant | ARBITRÉE, option B | INC-06 clos côté arbitrage de périmètre ; CNAM/mutuelles exclues de la v1. |
| D15 — multi-officines | À RÉEXAMINER (précision) | Distinguer une pharmacie d'un dépôt/annexe de cette même pharmacie. |
| D37 — périmètre CNAM | ARBITRÉE | CNAM/mutuelles hors v1 ; compatibilité future préservée ; conventions privées et remboursement par l'assuré dans le périmètre B. |
| D40 — réservation sans avance | ARBITRÉE | État postérieur au registre v1.2.1 ; appliquer la matrice PO courante et ses addenda. |
| D44 — modèle EXT04 | ARBITRÉE, option B | Modèle complet prévu ; périmètre v1 limité ; aucune convention active par défaut. |
| D72–D86 | ARBITRÉES | Les arbitrages de gouvernance/catalogue/finance sont ceux de la matrice PO v1.3.5 ; les exigences réglementaires et preuves restent distinctes. |
| D1, D4–D5, D7–D14, D16–D36, D38–D39, D41–D43, D45–D58, D59–D60, D62–D65, D67–D71 | Statuts selon la matrice v1.3.5 | Les propositions restent des propositions ; l'intégration documentaire d'une extension ne les arbitre pas. |
| D61, D66 | CADUQUES | Ne pas les réintroduire comme décisions actives. |

Les totaux 16/63/5/2 de la conception et du registre du 04/11 sont historiques. La matrice PO v1.3.5 fait foi pour le total courant.

## 4. Réconciliation des arbitrages ARB

| ARB | Objet historique | État au 29/11/2026 | Lecture à appliquer |
|---|---|---|---|
| ARB-01 | Moteur d'exécution et moteur de base | **OUVERT** | Aucun moteur choisi ; PT-13 et preuves comparatives requis. |
| ARB-02 | Isolation des pharmacies | **FERMÉ par D3** | Base physiquement distincte par pharmacie ; aucune base métier partagée. |
| ARB-03 | Périmètre tiers payant | **INCOHÉRENCE DOCUMENTAIRE À RÉCONCILIER** | D6/D37/D44 et INC-06 sont arbitrés/clos côté périmètre, mais la matrice v1.3.5 §9 liste encore ARB-03 parmi les ouverts. |
| ARB-04 | Récupération du Super Admin | **OUVERT — aucune clôture identifiée** | Procédure de récupération non réputée arbitrée. |
| ARB-05 | Super Admin en installation locale | **OUVERT — aucune clôture identifiée** | Autonomie On-Premises exigée ; choix de fonctionnement local à trancher. |
| ARB-06 | Fin d'abonnement/licence/module | **OUVERT** | Lecture seule, export et absence de destruction restent une proposition historique, non un arbitrage identifié. |
| ARB-07 | Validation à distance en mode B | **OUVERT** | Accès distant à l'initiative de la pharmacie ; modalités non réputées arbitrées. |
| ARB-08 | Configuration de référence du mode B | **OUVERT** | Configuration minimale et prototype installateur à instruire. |
| ARB-09 | Accès de l'éditeur aux données | **OUVERT** | Moindre privilège et accès temporaire autorisé explicités comme exigences ; pas de clôture d'arbitrage constatée. |
| ARB-10 | Portée du second collaborateur | **OUVERT — aucune clôture identifiée** | Ne pas déduire une clôture d'une règle de délégation voisine. |
| ARB-11 | Titulaire et administrateur | **OUVERT — aucune clôture identifiée** | Ne pas confondre titulaire et administrateur sans arbitrage explicite. |
| ARB-12 | Code d'accès initial | **OUVERT — aucune clôture identifiée** | Canal et durée de validité restent à préciser. |
| ARB-13 | Nom du client dans le registre des services | **OUVERT — aucune clôture identifiée** | La limitation des données cliniques ne tranche pas le choix du champ nominatif. |
| ARB-14 | Ordre de validation des extensions | **OUVERT — aucune clôture identifiée** | L'ordre séquentiel reste une recommandation tant qu'il n'est pas arbitré. |

### 4.1 INC-06 : ce qui est clos et ce qui ne l'est pas

L'arbitrage PO option B du 27/11 ferme INC-06 côté choix de périmètre et arbitre D6, D37 et D44. Il ne ferme pas :
- les vérifications réglementaires et conventionnelles R23–R33 ;
- la possibilité d'activer ultérieurement un flux CNAM sans vérification officielle et validation PO distincte ;
- les autres décisions proposées D45–D58 ;
- les questions techniques de réalisation du modèle complet.

Aucun flux CNAM ou mutuelle n'est autorisé pour la v1.

### 4.2 Écart documentaire ARB-03 / INC-06

La matrice v1.3.5 §8 quaterdecies indique que D6/D37/D44 sont arbitrées et INC-06 clos côté arbitrage du périmètre. Pourtant, son §9 mentionne encore « ARB-03 à ARB-14 : ouverts ». Le registre v1.2.1 lie ARB-03 à INC-06, R23 et R31.

**Traitement prudent :** l'arbitrage métier du périmètre v1 est acquis ; la ligne de suivi ARB-03 n'est pas synchronisée avec cet arbitrage. Cette divergence doit être corrigée dans une future révision de la matrice/du registre par la procédure documentaire applicable. Le présent audit ne modifie aucun statut PO.

## 5. Points réglementaires R1–R55

Le registre v1.2.1 les indiquait tous OUVERTS. Les sources postérieures examinées ne fournissent pas de preuve générale permettant de les fermer.

- **R23–R33 :** restent explicitement à instruire ; aucune activation CNAM ne peut être déduite d'un arbitrage de périmètre.
- **R44 (TVA/fiscalité) :** reste un point réglementaire à vérifier. Le taux de 7 % est le défaut opérationnel tunisien décidé par le PO, modifiable par le titulaire selon le produit et les règles applicables ; ce paramètre ne constitue pas une validation réglementaire de tous les taux.
- **R1, R10, R52–R55 :** restent des sujets juridiques/confidentialité/responsabilités à documenter ; les principes de sécurité décrits ne remplacent pas les avis et sources officiels.
- **Autres R :** aucune clôture n'est prononcée ici faute de preuve officielle datée et rattachée à chaque identifiant.

Statut prudent : **R1–R55 à maintenir ouverts tant qu'une preuve de clôture propre à chaque point n'est pas enregistrée**. Cela n'affirme pas qu'aucun travail intermédiaire n'a été fait ; cela évite une fermeture par déduction.

## 6. Points documentaires PD-01 à PD-08

Le registre v1.2.1 donnait PD-03 comme PARTIELLEMENT TRAITÉ et PD-01, PD-02, PD-04 à PD-08 comme OUVERTS. Les contrôles actuels ne permettent pas de recalculer proprement tous les statuts PD à partir de leurs critères d'origine.

| Point | État historique | Constat actuel de ce contrôle |
|---|---|---|
| PD-01 — validation formelle des extensions | OUVERT | Les addenda clarifient certains périmètres, mais ne valident pas globalement EXT02–EXT06. |
| PD-02 — journal du projet | OUVERT | Aucune preuve de clôture examinée. |
| PD-03 — README / dossier v1.1 | PARTIELLEMENT TRAITÉ | Les index du dépôt ont évolué ; vérifier le critère exact avant clôture. |
| PD-04 — grilles d'arbitrage | OUVERT | La matrice PO courante existe ; cela ne prouve pas que toutes les grilles d'extension sont closes. |
| PD-05 — schéma détaillé par lot | OUVERT | Aucun schéma SQL ou migration n'est validé par cet audit ; migration 0022 non créée. |
| PD-06 — sources juridiques | OUVERT | Des recherches documentaires existent, mais aucune clôture globale des points réglementaires n'est établie. |
| PD-07 — maquettes par format | OUVERT | Pas de preuve de clôture dans les sources examinées. |
| PD-08 — documents contractuels | OUVERT | Pas de preuve de clôture dans les sources examinées. |

Ces statuts ne sont pas des arbitrages nouveaux ; une revue PD dédiée devra s'appuyer sur les livrables précis et les critères de clôture d'origine.

## 7. Prototypes techniques PT-01 à PT-13

Le registre v1.2.1 exige un rapport de résultat pour chaque prototype et précise que PT-13 conditionne ARB-01. Aucun résultat de prototype n'est déclaré PASS dans le présent audit.

- **PT-13 :** à instruire ; comparatif des moteurs requis avant ARB-01.
- **PT-05 / PT-06 :** les exigences de base distincte, routage et migrations par base sont conservées ; preuves de tests multi-pharmacies et migrations multi-bases non établies ici.
- **PT-07 :** configuration de référence On-Premises et installateur restent à instruire.
- **PT-12 :** la proposition de paquets signés reste non validée (INC-27) ; aucun rapport de prototype vérifié ici.
- **PT-01 à PT-04 et PT-08 à PT-11 :** aucun rapport de prototype clôturé n'a été identifié dans les sources consultées pour ce rapprochement.

Prototype décrit, test spécifié ou architecture proposée ne signifie pas prototype exécuté ni preuve validée.

## 8. Contradictions historiques et sujets toujours ouverts

| Sujet historique | État au 29/11/2026 |
|---|---|
| INC-06 — tiers payant v1 | **Clos côté arbitrage du périmètre** par option B ; R23–R33 restent ouverts ; incohérence ARB-03 signalée. |
| INC-13 — accès éditeur aux données | Principes de moindre privilège clarifiés ; exigences de sécurité à prouver ; arbitrage/validation réglementaire non réputé clos. |
| INC-14 — Super Admin en mode B | Autonomie locale exigée ; ARB-05 ouvert ; choix détaillé non arbitré. |
| INC-27 — paquets de référentiels signés | Proposition non validée ; PT-12 requis. |
| INC-39 — architecture portable | Architecture cible non validée ; ARB-01 ouvert et D2 à réexaminer. |

Les autres contradictions de l'audit de cohérence v1.2.1 ne sont pas déclarées closes par simple ancienneté. Elles doivent être rapprochées des extensions, décisions PO et preuves correspondantes avant toute clôture.

## 9. Conséquences pour l'architecture SaaS / On-Premises

Principes à conserver :
- un même cœur fonctionnel pour SaaS et On-Premises ;
- une base physiquement distincte par pharmacie dans les deux modes (D3) ;
- tenant_id en défense en profondeur, routage de base côté serveur depuis la pharmacie authentifiée ;
- sauvegarde, restauration et migrations indépendantes par base ;
- On-Premises autonome, sans dépendance permanente aux serveurs APEX ;
- Super Admin APEX distinct de l'administration locale, sans accès libre aux données métier d'une pharmacie.

**Statut technique : NON VALIDÉ.** Le choix du moteur, le schéma instance/officine, les contrats d'adaptateurs, les mécanismes de licence, l'installation locale, les sauvegardes/restaurations et les tests d'isolation doivent encore être instruits et prouvés.

## 10. Portes et limites opérationnelles actuelles

Le présent rapprochement ne modifie pas les décisions PO du 28/11/2026 :
- PR-0 STOCK : **NON VALIDÉ** ;
- TMPDIR dédié conforme : **NON VALIDÉ** ; plafond opérationnel conservateur 150 000 Ko jusqu'à décision contraire ;
- baseline STOCK : **NON EXÉCUTÉE** ;
- phase 2 / navigateur / validations visuelles mobiles : **SUSPENDUE / NON VÉRIFIÉES** ;
- EXT4 : aucune réparation autorisée ni réalisée ;
- migration 0022 : **NON CRÉÉE** ;
- O-5, O-6, O-9, O-10 : OUVERTS ; V-3 NON APPROUVÉ ; C7b NON VÉRIFIÉ ;
- aucun G6/G7 autorisé.

Aucun code, schéma, test, prototype, build, migration, déploiement, DEMO, service PM2/systemd, nettoyage ou réparation système n'a été exécuté ou modifié dans le cadre de cet audit.

## 11. Actions documentaires consolidées

1. Synchroniser, par révision documentaire contrôlée, le statut ARB-03 avec l'arbitrage INC-06 sans rouvrir D6/D37/D44.
2. Achever la publication individuelle, octet pour octet, des cinq livrables v1.2.1 retrouvés dans l'archive ; recalculer les SHA-256 après publication.
3. Mettre à jour le registre historique dans une nouvelle version seulement après revue des preuves R, PD et PT ; ne pas modifier la version historique v1.2.1.
4. Poursuivre la réconciliation EXT02–EXT06 et la conception SaaS/On-Premises sans promouvoir les propositions en décisions.
5. Conserver PR-0 et les interdictions techniques dans leur état actuel jusqu'à décision PO distincte.

## 12. Sources et portée

Sources principales examinées :
- registre REGISTRE_POINTS_OUVERTS_PHARMOS_v1.2.1.md, extrait de l'archive vérifiée du 27/11/2026 ; SHA-256 c9d4185914460d4c768256aa01474fe0bc58d8afe1623c3597ccec11c16c6a15 ;
- matrice PO MATRICE_DECISIONS_D1_D86_v1.3.5.md ;
- addendum ADDENDUM_CONCEPTION_V1_2_1_RECONCILIATION_SECURITE_ET_OPTION_B_20261128.md ;
- décision PO DECISION_PO_RECONCILIATION_P84_P86_P87_P88_P92_20261128.md ;
- audit documentaire global v0.47 et état documentaire de l'architecture du 28/11/2026.

Le registre v1.2.1 est conservé comme source historique. Ce rapport ne le réécrit pas et ne vaut ni validation intégrale de la conception, ni GO technique, ni clôture réglementaire.

---
**Fin de l'audit documentaire global v0.48.**
