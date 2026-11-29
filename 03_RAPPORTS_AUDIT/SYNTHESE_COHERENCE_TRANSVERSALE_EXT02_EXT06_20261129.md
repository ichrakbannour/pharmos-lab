# PHARM'OS — Synthèse de cohérence transversale EXT02–EXT06

**Date :** 29/11/2026  
**Références :** matrice PO D1–D86 v1.3.5 ; clarifications PO datées ; audits globaux v0.67 à v0.73 ; sources originales de l'archive complète.  
**Statut :** synthèse documentaire, sans arbitrage nouveau ni autorisation technique.

## 1. Hiérarchie de référence

Pour toute lecture ou révision ultérieure :

1. Arbitrages PO D1–D86 v1.3.5 et clarifications PO datées ultérieures.
2. Décisions PO métier explicitement consignées dans les sources et addenda, dans la mesure où elles ne sont pas supersédées.
3. Addenda de réconciliation EXT02–EXT06 publiés.
4. Copies principales EXT02–EXT06, désormais enrichies sélectivement.
5. Sources archivées, utiles pour l'historique mais non prioritaires sur les décisions plus récentes.

Aucun addendum ni audit ne crée une décision D ou ne transforme une proposition technique en fonctionnalité approuvée.

## 2. Règles transversales à préserver

| Sujet | Règle courante | Réserve / frontière |
|---|---|---|
| Autorité locale | ADMIN-PHARMACIEN titulaire = autorité de l'officine | Aucun droit ADMIN implicite pour un remplaçant |
| SUPERADMIN APEX | Gouvernance globale de la plateforme SaaS/On-Prem, comptes et licences | Isolation des données officines ; accès aux données soumis aux contrôles et R52/R53 |
| Droits | Rôle + permissions effectives + habilitations/qualifications + statut/présence + portée/plafonds | Aucun héritage automatique ; octroi individuel explicite quand requis |
| Sessions et journée | Plusieurs sessions nominatives par journée ; clôture session distincte de clôture journée | Schéma et lien à accounting_periods non définis ; QPF-19/QPF-24 ouverts |
| Régularisation caisse | A_REGULARISER est un ecart_statut ; blocage de la journée jusqu'à régularisation tracée | cash.session.regularize et modalités de délégation doivent rester conformes aux droits effectivement définis |
| Clôture journée | cash.accounting_day.close est un nom proposé, distinct de accounting.period.close | Permission non créée ; attribution finale et périmètre à confirmer |
| Dépôt espèces | Transfert interne en deux étapes ; retrait et crédit distincts ; attente non incluse dans les fonds bancaires disponibles | R49 et validations comptables externes ouvertes |
| Correction/annulation | Titulaire agit sur ses opérations ; collaborateur uniquement avec droit préattribué explicitement ; exécution immédiate une fois autorisée | Noms, découpage, portée et plafonds des permissions sale.void.* restent partiellement ouverts |
| Correction financière | finance.operations.correct proposée, distincte de sale.void.* et de la modification ordinaire | Non créée ; périmètre et plafonds à préciser |
| Réintégration stock | stock.return.decide exige octroi individuel explicite ADMIN ; pas de valeur par défaut | Contrôle serveur et preuves non réalisés ; D74 |
| Date d'annulation | Jour calendaire par défaut ; GARDES/PERMANENTE sous conditions PO | Aucun retour à D61 ; D75 |
| Organismes payeurs | V1 : remboursement par l'assuré et conventions privées dans le modèle à préparer ; aucune convention active par défaut | Tiers payant CNAM/mutuelles exclu de la V1 ; D45–D58 et R23–R33 à instruire |
| Comptabilité | Partie double M20 à titre indicatif ; écritures validées immuables ; corrections par contre-passation | R46 ouvert ; ARB-01 moteur non choisi ; aucun choix SQLite |
| Plan comptable | Plan standard indicatif fourni, adaptable par l'ADMIN, sans validation préalable obligatoire d'un expert-comptable | Ne vaut pas validation des comptes officiels ; R46 ouvert |
| TVA | Champ présent par produit, prérempli à 7 %, modification réservée au titulaire, y compris 0 %, historisation et taux figé sur vente | 7 % n'est pas un taux légal universel ; R44 ouvert |
| Services | Définition par la pharmacie ; registre minimal opération/type, nom client, date ; pas de dossier clinique ni mesures structurées | R47/R54 ouverts |
| Multi-officines | Une officine = un tenant et une base physiquement distincte ; compatibilité future uniquement | Pas de stock partagé ni de comptabilité consolidée ; R50/R52/R55 ouverts |
| Alertes | Niveaux CRITIQUE/ÉLEVÉ/INFORMATION, cycle historisé, clôture motivée, réouverture possible | Rôle pharmacien responsable, audiences, permissions et seuils encore non tranchés |

## 3. Points ouverts à ne pas perdre

### 3.1 Autorisations et conception fonctionnelle

- QPF-19 / QPF-24 : schéma de journée comptable, lien avec période comptable, attribution finale de cash.accounting_day.close, modalités de délégation.
- HAR-33 / HAR-34 : moyen de remboursement d'origine inutilisable ou multiple, paiement mixte et exceptions.
- QPF-21 / QPF-24 : avances, annulation, non-retrait, droit d'examen et permission corrective financière.
- D45–D58 : propositions EXT04 non globalement arbitrées.
- D59–D71 : propositions EXT05 non globalement arbitrées, sauf D61/D66 caduques.
- finance.operations.correct : nom proposé, non créé ; périmètre, plafonds et interaction avec les permissions de vente à préciser.
- Alertes PHARM'OS CONTROL & AUDIT : rôle et périmètre du pharmacien responsable, audience et clôture des alertes critiques, seuils et permissions nommées.
- EXT06 W13–W15, CP1–CP13, EX1–EX11, MT1–MT11 et MO1–MO10 : spécifications de conception, non implémentées.

### 3.2 Validation externe

- R1–R55 : 55 points historiques ouverts dans le registre retrouvé.
- VEF-01 à VEF-13 : NON OBTENUES selon le registre historique.
- R23–R33 : organismes, conventions et tiers payant.
- R34–R41 : annulations, retours, réglementés et obligations associées.
- R42–R51 : catalogue, fiscalité, M20, services, paie, multi-officines et référentiels.
- R52–R55 : accès éditeur, suppression des données, services nominatifs et responsabilités On-Prem.

Aucune conclusion de conformité réglementaire, fiscale, comptable, juridique ou conventionnelle ne peut être tirée de ces documents.

## 4. Compteurs et état de validation

- Matrice D1–D86 v1.3.5 : 20 arbitrées, 61 proposées, 3 à réexaminer, 2 caduques.
- Aucun D87 créé.
- D17–D26 restent proposées.
- D45–D58 restent proposées.
- D59–D71 restent proposées, hors D61/D66 caduques.
- PR-0 STOCK : **NON VALIDÉ** ; phase 2 : **SUSPENDUE** ; migration 0022 absente.
- Aucun test de conformité ou test technique n'a été exécuté dans le cadre de cette mission documentaire.

## 5. Travaux documentaires terminés dans cette tranche

- EXT02 : comparaison source v1.0.6 ; intégration des §§7.7 et 9.4 ; précisions QPF supplémentaires intégrées ; addenda corrigés.
- EXT03 : comparaison source v1.1 ; détails D28/D29/D33/D34/D39 rétablis par addendum et copie principale.
- EXT04 : source v1.0 contrôlée ; workflows et écrans classés selon option B ; périmètre privé non surinterprété.
- EXT05 : comparaison source v1.0.7 ; D74/D75 et décision du 20/11 préservées ; compléments PO sur avances et corrections financières intégrés.
- EXT06 : source v1.1.6 réconciliée ; compléments W4-D, W13–W15, CP/EX/MT/MO intégrés sélectivement.

## 6. Interdictions et limites opérationnelles

Cette synthèse n'autorise aucun code, schéma, migration, test, build, prototype, déploiement, intervention DEMO, opération PM2/systemd, nettoyage, réparation EXT4 ou changement de service. Les autorisations techniques restent celles explicitement données par le PO, dans leur périmètre et leur séquence propres.

## 7. Plan d'achèvement accéléré — lots consolidés

Ce plan remplace les vérifications dispersées par trois lots de clôture documentaire. Il ne modifie aucun statut R, D, QPF, HAR, VEF ou PR-0.

### Lot A — Cohérence interne et décisions PO (priorité immédiate)

| Sous-ensemble | Contrôle groupé | Résultat exigé |
|---|---|---|
| EXT02 / caisse-finance | QPF-18 à QPF-24, HAR-37 à HAR-48, permissions de clôture, dates et dépôts | Une seule lecture cohérente entre EXT02, EXT05, EXT06 et les décisions PO ; chaque reliquat est explicitement conservé |
| EXT04 / conventions | D44, D45–D58, R23–R33, remboursement assuré et conventions privées | Frontière V1/futur sans activer implicitement un flux privé ou CNAM/mutuelle |
| EXT05 / opérations correctives | Décision PO du 20/11, D59–D71, D61/D66 caduques, D74/D75, avances et corrections financières | Aucun droit proposé présenté comme créé ; aucune ancienne règle caduque réintroduite |
| EXT06 / gouvernance-finance | D72–D86, W4-D, W13–W15, CP/EX/MT/MO, M20 et multi-officines | Détails de conception conservés sans choix de moteur, implémentation ou validation comptable fictive |
| Registre R1–R55 | Concordance de chaque point avec les clarifications PO postérieures | Maintien des 55 points ouverts tant qu'une preuve externe compétente n'est pas reçue |

### Lot B — Dossier unique des validations externes

Regrouper les VEF-01 à VEF-13 et les R concernés dans une seule table de suivi : autorité ou interlocuteur compétent, pièce attendue, point bloqué et conséquence produit. Les validations externes ne seront jamais déclarées acquises sur la seule base d'une source secondaire, d'une hypothèse ou d'un document de conception.

### Lot C — Conditions de reprise technique

Consolider, sans exécution, les prérequis techniques qui restent distincts de l'audit documentaire : ARB-01/PT-13 (moteur), preuves de sécurité et d'isolation par officine, PR-0 STOCK NON VALIDÉ, migration 0022 absente et phase 2 SUSPENDUE. Aucun test, prototype, build, migration ou déploiement ne démarre sans autorisation PO explicite et périmètre défini.

### Règles de clôture de la mission documentaire

- Un seul rapport final consolidé sera produit après les lots A et B ; les rapports intermédiaires ne seront ajoutés qu'en présence d'une anomalie substantielle nécessitant une trace autonome.
- Les points R ne sont pas fermés par une clarification métier PO lorsqu'une validation réglementaire ou contractuelle externe est exigée.
- Les décisions déjà arbitrées ne seront pas redemandées ; les propositions, décisions caduques et validations manquantes resteront clairement distinguées.
- La mission documentaire ne vaut ni validation technique, ni GO de mise en service.


---
**Note de pilotage :** les lots A et B constituent le travail restant de l'audit documentaire. Le lot C est un relevé de prérequis pour une phase ultérieure, pas une autorisation de l'engager.


---
**Fin de la synthèse de cohérence transversale EXT02–EXT06.**
