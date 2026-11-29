# PHARM'OS — EXT06 : addendum de réconciliation détaillée de la source v1.1.6

**Date :** 29/11/2026  
**Source :** `docs/EXT06_CATALOGUE_GOUVERNANCE_FINANCE_v1.1.6.md`, archive complète `PHARMOS_SOURCE_EXPORT_20261127(1).zip` (215 399 octets, 1 711 lignes, SHA-256 `7322bae07aafacd006980d35ae1370f9c71e8659061330aeea36dcaf0be34b88`).  
**Copie courante :** `EXT06_CATALOGUE_GOUVERNANCE_FINANCE (1).md` — copie avant intégration (128 378 octets, 1 109 lignes, Git blob `6505c10a871a197b476135c246720c7c09a768d0`) ; copie actuelle après intégration sélective §11.1.2 : 1 223 lignes, Git blob `122833eea1220d9dca6cc14456be06de2e4a8b2b`.  
**Référence normative :** matrice PO D1–D86 v1.3.5 et clarifications PO datées.  
**Statut :** addendum documentaire ; aucune décision D nouvelle, aucun code, schéma, test, migration ou GO technique.

## 1. Règle de lecture

La source v1.1.6 contient déjà le cadre D72–D86 et de nombreux détails de conception. Elle est toutefois antérieure à la matrice PO v1.3.5 courante, à la clarification TVA du 27/11 et à INC-06 option B. Ses statuts et formulations historiques ne peuvent donc pas être repris sans contrôle.

La copie courante GitHub reste la référence publiée pour les arbitrages PO. Le présent addendum rétablit les détails structurants de v1.1.6 qui ne sont pas représentés distinctement dans la copie courante, en séparant :
- **règle PO arbitrée** : à préserver telle que formulée dans la matrice v1.3.5 ;
- **détail de conception source** : à conserver comme spécification ou proposition, sans le transformer en arbitrage ;
- **choix technique non tranché** : à prototyper après autorisation ; ARB-01 reste ouvert ;
- **validation externe** : R correspondants restent ouverts jusqu'à preuve officielle.

## 2. Réconciliation D72–D86 : divergences historiques à ne pas réintroduire

| Décision | Statut courant | Formulation source v1.1.6 | Lecture à appliquer dans la copie courante |
|---|---|---|---|
| D72 | ARBITRÉE | La source v1.1.6 rattache D72 à la perte d'accès de l'administrateur local et à une procédure de secours APEX ; certaines notes historiques évoquent un support APEX sans accès aux données. | La matrice v1.3.5 fait foi : SUPERADMIN APEX immuable, gouvernance globale des comptes administrateurs de pharmacies, récupération sécurisée et distinction accès/données. Ne pas fusionner la procédure de secours locale historique et la gouvernance SUPERADMIN sous une seule formulation. R52/R53 restent ouverts. |
| D73 | ARBITRÉE | Validation à distance par l'administrateur seul, MFA step-up, confirmation explicite, motif obligatoire, opération identifiée par empreinte, autorisation unique et expirante, journalisation, aucune substitution/délégation, réglementés exclus. | Les garanties D73 sont à préserver. La copie courante contient un résumé de W4 mais ne reprend pas le workflow W4-D détaillé. Le §3 du présent addendum le rétablit comme spécification de sécurité, sans imposer de schéma/API final. |
| D74 | ARBITRÉE | La source v1.1.6 décrit une décision immédiate par un second collaborateur habilité. | La matrice v1.3.5 prévaut : le second collaborateur ne peut réintégrer que si l'administrateur lui a explicitement accordé le droit dédié. Aucun droit par défaut lié à un rôle. |
| D75 | ARBITRÉE | La source contient W16 : jour calendaire par défaut ; variantes GARDES/PERMANENTE ; activation explicite, motif, MFA, versionnement, journalisation et absence de rétroactivité. | La copie courante §5.2 reprend déjà les conditions essentielles D75. Le workflow W16 n'est pas repris comme section autonome, mais son détail doit être conservé par renvoi au §5.2 ; ne pas créer un second paramétrage concurrent. |
| D76 | ARBITRÉE | Suppression du bucket physique `RESERVE`, réservation logique séparée. | Conforme à la matrice courante. |
| D77 | ARBITRÉE | Accueil selon le rôle. | La matrice v1.3.5 précise : rôle **et permissions effectives**. Les menus et tuiles ne doivent jamais être calculés sur le seul rôle. |
| D78 | ARBITRÉE | La source historique envisageait des observations/mesures et des exigences d'autorisation par service. | La matrice v1.3.5 et la copie courante W8/SV1–SV9 prévalent : service défini par la pharmacie, aucun catalogue universel, registre minimal type d'opération + nom du client + date, pas de dossier clinique ni de mesure structurée, pas de blocage réglementaire non arbitré. R47 et R54 restent ouverts. |
| D79 | ARBITRÉE | Permission dédiée de lecture des marges. | `analytics.margin.read` s'applique à G25, écrans, API, agrégats et exports ; le seul `ANALYTICS.READ` ne suffit pas. |
| D80 | ARBITRÉE | Partie double M20, libellé « Comptabilité à titre indicatif », immutabilité et correction par contre-passation. | Préserver le libellé exact, l'immutabilité des écritures validées et la correction par contre-passation + nouvelle écriture. Les mécanismes techniques CP1–CP13 restent une conception à valider/prototyper, pas un choix de moteur. R46 et ARB-01 restent ouverts. |
| D81 | ARBITRÉE | Import des montants de paie, sans moteur de paie. | Aucun moteur de paie intégré ; les données individuelles restent soumises à confidentialité et R50. |
| D82 | ARBITRÉE | Réouverture de période par l'administrateur avec motif, interdite après export définitif. | Préserver le verrou après export définitif. Les contrôles mensuels W13 sont une proposition de conception à détailler. |
| D83 | ARBITRÉE | La source v1.1.6 présentait le modèle de plan de comptes comme inactif jusqu'à validation de l'expert-comptable. | Cette condition est **supersédée** : la matrice v1.3.5 prévoit un modèle standard indicatif, adaptable par l'administrateur, sans validation préalable obligatoire d'un expert-comptable. Ne pas réintroduire l'ancienne condition. R46 reste ouvert pour conformité comptable externe. |
| D84 | ARBITRÉE | Classification standard interne distincte des référentiels officiels. | Conforme à la matrice courante ; référentiel réglementaire officiel reste distinct, R43 ouvert. |
| D85 | ARBITRÉE | Rapprochement proposé automatiquement puis confirmé par un humain. | Confirmation humaine obligatoire ; aucun lettrage silencieux. |
| D86 | ARBITRÉE | Seuil de validation des charges paramétrable. | Paramétrage par l'administrateur, traçabilité conservée. |

## 3. D73 — spécification de validation à distance à préserver

Le workflow W4-D de la source v1.1.6 décrit les garanties détaillées suivantes, cohérentes avec D73 :

1. **Demande** : créée côté serveur, liée à une opération précise, au demandeur et à l'officine ; motif obligatoire ; expiration bornée par le serveur ; notification à l'administrateur actif uniquement.
2. **Examen** : l'administrateur voit l'opération exacte, ses lignes/montants, le demandeur, le motif et le plafond dépassé.
3. **Décision** : motif obligatoire même en cas de refus ; confirmation explicite de cette opération seulement ; MFA step-up au moment de la décision. Le PIN de caisse n'est pas un facteur MFA distant.
4. **Garde serveur** : décideur = administrateur actif ; décideur différent du demandeur ; session valide ; MFA récent ; demande non expirée ; empreinte de l'opération inchangée.
5. **Autorisation** : usage unique, liée à l'opération, à l'officine, au demandeur et à l'expiration ; stocker un hachage du jeton, jamais le secret en clair.
6. **Exécution** : consommation atomique de l'autorisation ; si elle est expirée, déjà utilisée, révoquée ou si l'opération a changé, l'opération entière échoue.
7. **Cas particuliers** : changement d'administrateur entre demande/décision/exécution = expiration ou révocation ; aucune délégation du pouvoir de décider ; aucune validation à distance pour les produits réglementés.
8. **Journal** : demande, notification, consultation, décision, échec MFA, expiration, révocation, tentative de réutilisation et consommation ; aucun secret MFA/jeton dans le journal.

**Limite technique :** `operation_fingerprint`, `approval_token_hash`, `remote_approval_ttl` et le schéma `permission_exceptions` sont des éléments de conception source. Ils doivent être confrontés au moteur et au modèle retenus après ARB-01/PT-13 ; aucune implémentation SQLite ou API n'est autorisée par cet addendum.

## 4. M20 — détails de conception source à conserver comme proposition

La source v1.1.6 contient les blocs W13, W14, W15, §5.13 et §5.14, qui ne sont pas représentés comme workflows/règles complets dans la copie courante.

### 4.1 W13 — clôture mensuelle de pré-comptabilité

La proposition source prévoit notamment :
- sessions de caisse clôturées/validées, bordereaux traités et rapprochements bancaires effectués ;
- tous les événements métier de la période traités par une écriture validée ou une exception ouverte ;
- aucune exception BLOQUANTE ouverte ; exceptions MAJEURES résolues ou justifiées ;
- brouillons comptables comptabilisés, abandonnés ou reportés avec motif ;
- balance débit = crédit, recalculée depuis les lignes ;
- contrôle d'intégrité des écritures et réconciliation stock/créances/dettes/caisse/métriques ;
- validation de période, cliché `financial_snapshots`, export contrôlé ;
- correction après verrouillage par régularisation dans une période ouverte ; réouverture selon D82, interdite après export définitif.

Ce workflow est une spécification de conception. R46 reste ouvert ; aucune clôture comptable réelle n'est validée par ce texte.

### 4.2 W14 — exceptions comptables

La source propose un registre `accounting_exceptions` pour les anomalies de génération, déséquilibre, rapprochement, tiers, caisse, stock, métriques, brouillon, intégrité et export. Chaque exception est reliée à l'événement d'origine, porte un montant concerné et un écart, un responsable, une gravité et une échéance. Les voies de résolution envisagées sont :
- correction du paramétrage puis régénération idempotente ;
- écriture de régularisation ;
- contre-passation et reprise ;
- écart justifié sans écriture.

Les opérations métier validées ne doivent jamais être annulées ou masquées par une erreur comptable. Les exceptions majeures/bloquantes exigent une clôture contrôlée. Ces règles restent des propositions de conception à valider ; aucune table n'est créée par cet addendum.

### 4.3 W15 — brouillons d'écritures

La source distingue les brouillons des écritures validées :
- seul un brouillon EN_COURS est modifiable ;
- le brouillon n'a pas de numéro d'écriture et n'apparaît pas au grand livre, à la balance ou aux exports ;
- la validation exige un valideur différent de l'auteur, une période ouverte, des comptes actifs et l'équilibre débit/crédit ;
- l'écriture et le changement d'état du brouillon sont atomiques ;
- un rejet conserve le motif et permet une nouvelle version ; une écriture comptabilisée ou un brouillon abandonné est figé.

Ces états et workflows ne sont pas des fonctionnalités livrées ni des tests exécutés.

### 4.4 §5.13 — immutabilité, idempotence et atomicité (CP1–CP13)

La source v1.1.6 spécifie treize contrôles :
- CP1 immutabilité des écritures validées ;
- CP2 correction uniquement par contre-passation et nouvelle écriture ;
- CP3 brouillons distincts des écritures ;
- CP4 unicité d'une écriture par événement et version de règle ;
- CP5 changement de version de règle sans double écriture active ;
- CP6 idempotence des traitements ;
- CP7 relance technique sans doublon ;
- CP8 batch atomique avec contrôle débit/crédit sur l'ensemble des lignes ;
- CP9 scellement empêchant l'ajout de lignes après validation ;
- CP10 contrôle d'intégrité avant validation/export ;
- CP11 numérotation continue par journal et exercice ;
- CP12 interdiction d'écrire dans une période verrouillée/exportée ;
- CP13 contrôles d'export et conservation de l'empreinte.

**Réserve ARB-01 :** la source détaille des déclencheurs SQLite, des contraintes différées, des batches D1 et `RAISE(ABORT)`. Ces mécanismes sont spécifiques à une option technique et ne doivent pas être repris comme choix définitif : le moteur reste non choisi. Les invariants fonctionnels D80 sont arbitrés ; leur réalisation technique doit être démontrée par prototypes et tests autorisés.

### 4.5 §5.14 — exceptions comptables (EX1–EX11)

Les onze règles source portent sur l'enregistrement de toute anomalie, son origine, les montants concernés, l'affectation d'un responsable, le suivi jusqu'à clôture, la non-altération de l'opération métier validée, la déduplication, la reprise idempotente, la régularisation par brouillon/contre-passation, le rapport mensuel et l'exclusion des données de santé/paie individuelles des détails et de l'IA externe.

Ces règles constituent une proposition de conception, non une validation de conformité comptable ni une implémentation.

## 5. Couche métriques, rentabilité et multi-officines

### 5.1 Métriques et définitions financières

La source v1.1.6 précise cinq grandeurs distinctes : chiffre d'affaires, CA encaissé, marge commerciale, marge réalisée et résultat de gestion, ainsi que coût des ventes, créances, dettes, encaissements, décaissements, trésorerie et charges d'exploitation.

Elle ajoute MT1–MT11 : granularité par officine/jour/métrique/dimension, clé unique, dimensions, axes multi-valeurs, distinction flux/stock, traitement des corrections à leur date d'exécution, recalcul idempotent depuis les registres, gel après verrouillage, dates de rattachement, contrôles quotidiens et source unique des tableaux de bord.

La copie courante ne reprend qu'un tableau simplifié de définitions. Les définitions comptables et de gestion de la source doivent rester **indicatives** tant que R46 n'est pas validé ; aucune formule ne doit être présentée comme une règle comptable officielle. La portée CNAM/mutuelles doit en outre respecter l'option B et les exclusions V1 de l'addendum EXT04.

### 5.2 G25 — rentabilité commerciale

La source propose des indicateurs de marge/rotation, capital immobilisé, risque de péremption, rentabilité par famille, performance par laboratoire/marque et matrice marge × rotation. Les seuils sont paramétrables, sans seuil universel imposé. L'accès aux montants de marge reste soumis à D79 et à `analytics.margin.read`. Les prix réglementés ne sont jamais présentés comme levier d'action ; R51 reste ouvert.

### 5.3 Multi-officines — compatibilité future

La source v1.1.6 précise que le module multi-officines n'est pas créé. Elle propose une compatibilité future :
- une officine = un tenant, avec sa base physiquement distincte (D3), ses utilisateurs, permissions, paramètres, stock et comptabilité ;
- une vue propriétaire future en lecture seule et agrégats uniquement, après autorisation explicite de chaque administrateur d'officine ;
- aucun stock commun, aucune écriture comptable consolidée, aucun transfert direct entre officines ;
- les dépôts/annexes restent des sites d'une même officine, pas des officines supplémentaires ;
- les tables d'organisation proposées restent futures/non créées.

D3 est arbitrée, mais la vue propriétaire, les conditions d'accès, la base légale et les responsabilités restent à vérifier (R50, R52, R55). Aucune table multi-officines n'est autorisée par ce document.

## 6. Matrices de tests source

La source v1.1.6 comporte des séries de tests S-ACC, S-EXC, S-MET, S-MOF et S-RNT, en complément des tests de gouvernance et de catalogue.

**Statut obligatoire de lecture :** spécifications uniquement. Aucun test de ces séries n'est réputé préparé, exécuté ou PASS sur la seule présence des scénarios dans l'archive. Leur exécution exige un périmètre technique autorisé, un moteur arrêté après ARB-01, un environnement identifié et des preuves conservées.

## 7. Points réglementaires associés

Les points suivants restent ouverts malgré les décisions métier :
- R44 : applicabilité fiscale réelle des taux TVA par produit/catégorie/service ;
- R46 : conformité du modèle M20, plan de comptes, écritures, journaux et exports ;
- R47 : légalité des services et personnels habilités ;
- R48 : responsabilité du titulaire, délégation et preuve des validations à distance ;
- R49 : règles fiscales des annulations et clôtures journalières ;
- R50 : données de paie et agrégats multi-officines ;
- R52–R55 : accès éditeur, suppression des données, services nominatifs et responsabilités On-Prem.

Aucun de ces points n'est fermé par le présent addendum. Les validations VEF-01 à VEF-13 demeurent NON OBTENUES dans le registre historique v1.2.13.

## 8. Actions documentaires

| ID | Action | Condition |
|---|---|---|
| EXT06-DOC-01 | Réintroduire W4-D D73 dans la copie courante ou maintenir un renvoi explicite vers ce bloc | Conserver les garanties D73 ; aucun choix API/DB final |
| EXT06-DOC-02 | Maintenir les détails D75 de §5.2 ; vérifier le paramétrage et les versions dans une révision contrôlée | Ne pas dupliquer le paramétrage W16 |
| EXT06-DOC-03 | Restaurer W13–W15 et CP1–CP13 / EX1–EX11 comme spécifications | D80/D82 préservées ; moteur ARB-01 non choisi |
| EXT06-DOC-04 | Réintégrer MT1–MT11 et les définitions détaillées des métriques | R46 ouvert ; option B EXT04 respectée |
| EXT06-DOC-05 | Réintégrer les règles de compatibilité multi-officines comme cible future | D3 respectée ; R50/R52/R55 ouverts ; aucune table créée |
| EXT06-DOC-06 | Conserver les suites S-ACC/S-EXC/S-MET/S-MOF/S-RNT dans le plan de preuves | Tests spécifiés, non exécutés |

Ces actions sont documentaires. Elles ne constituent ni un GO technique, ni une validation réglementaire, ni un arbitrage PO nouveau.

---
**Fin de l'addendum EXT06 v1.1.6.**
