# PHARM'OS — Addendum de provenance des sources EXT02, EXT04, EXT05, EXT06 et du registre réglementaire

**Date :** 29/11/2026  
**Source contrôlée :** archive utilisateur `PHARMOS_SOURCE_EXPORT_20261127(1).zip`, retrouvée dans la bibliothèque de fichiers et matérialisée pour contrôle.  
**Intégrité de l'archive :** 47 582 269 octets ; SHA-256 `9efbd14b4449d11a08b8ddd87efb170496c3275800763a96b6959b6cdea4c3ef` ; 1 917 entrées ZIP. L'empreinte correspond au manifeste de récupération v1.2.1 et à l'empreinte historique déjà enregistrée.  
**Nature :** contrôle de provenance et de couverture documentaire ; aucune décision PO nouvelle, aucun code, schéma, test, migration ou GO technique.

## 1. Correction importante de périmètre

Il faut distinguer deux archives qui ne sont pas interchangeables :

1. Le miroir `EXPORT_SOURCES_AUDIT_PHARMOS_20261127.zip`, de 42 fichiers, publié dans `07_SOURCES_ORIGINALES/` du dépôt GitHub. Il contient notamment EXT03 v1.1 et son audit, mais pas les sources originales complètes EXT02, EXT04, EXT05, EXT06 ni le registre R1–R55.
2. L'archive complète `PHARMOS_SOURCE_EXPORT_20261127(1).zip`, retrouvée dans la bibliothèque de fichiers de la conversation, contient 1 917 entrées et les versions originales listées ci-dessous.

La formulation de l'audit v0.65 selon laquelle la source EXT04 n'avait pas été retrouvée dans les éléments accessibles est donc **corrigée** : elle était absente du miroir de 42 fichiers, mais bien présente dans l'archive complète. Le présent addendum établit cette provenance.

## 2. Contrôle d'identité des sources et des copies GitHub

Les SHA-256 ci-dessous portent sur les octets extraits de l'archive. Les SHA Git blob portent sur les fichiers publiés dans `pharmos-lab/main`. Ce sont deux empreintes de nature différente ; leur non-égalité signifie que la copie GitHub n'est pas une copie octet pour octet de la source archivée.

| Extension | Source exacte dans l'archive | Taille source | SHA-256 source | Lignes source | Copie courante GitHub | Taille GitHub | Lignes GitHub | Git blob GitHub |
|---|---|---:|---|---:|---|---:|---:|---|
| EXT02 | `docs/EXT02_RH_TEAM_MANAGEMENT_v1.0.6.md` | 94 301 o | `f25e7e5a4af283b5e5ed89cc8dd24586ae3bb415124fb553487526adca0603c0` | 947 | `EXT02_RH_TEAM_MANAGEMENT.md` | 66 199 o | 805 | `36eedb67d41bbd1b69d014e5de8cfb929b2d4afb` |
| EXT04 | `docs/EXT04_CNAM_CONVENTIONS_ASSURANCES.md` (v1.0) | 78 637 o | `eb1993be0b5ccc1c7dd21bdf8ac11f83cdbde2b62972e0484ca7f067451846fe` | 847 | `EXT04_CNAM_CONVENTIONS_ASSURANCES.md` | 84 294 o | 855 | `07fa87bd0a35d53411b4aff3300740bbe7fc8a53` |
| EXT05 | `docs/EXT05_ANNULATIONS_RETOURS_DELEGATIONS_v1.0.7.md` | 94 849 o | `8463d88484ca3dd9787236bd27aacfe6aea06fbb05c55ffabc66fb2cce577e96` | 917 | `EXT05_ANNULATIONS_RETOURS_DELEGATIONS.md` | 75 008 o | 826 | `dab4bb2287da635739fbf8693945727a996bf8cc` |
| EXT06 | `docs/EXT06_CATALOGUE_GOUVERNANCE_FINANCE_v1.1.6.md` | 215 399 o | `7322bae07aafacd006980d35ae1370f9c71e8659061330aeea36dcaf0be34b88` | 1 711 | `EXT06_CATALOGUE_GOUVERNANCE_FINANCE (1).md` | 128 378 o | 1 109 | `af5b07bd6e3888e7f43e7badbf57e05e4d455491` |

**Résultat d'identité :** aucune des quatre copies actuelles n'est identique octet pour octet à la version source retenue dans l'archive. Cela ne signifie pas que les mises à jour PO sont erronées : les copies ont été modifiées et réconciliées à des dates ultérieures. En revanche, la différence de taille et de structure impose de ne pas présenter les copies courantes comme des reproductions intégrales des sources historiques.

## 3. Conclusions de couverture par extension

### 3.1 EXT02 — RH & équipes

- La source v1.0.6 contient 947 lignes ; la copie courante en contient 805.
- Le contrôle v0.59 avait déjà identifié les précisions QPF du 10/11 sur la distinction journée comptable / sessions de caisse, les sessions nominatives et les conditions bloquantes de clôture.
- L'addendum QPF du 29/11 rétablit ces règles dans la lecture de la copie publiée, mais **ne constitue pas une comparaison intégrale ligne à ligne** des 947 lignes de la source.
- QPF-19 reste ouvert : modèle de données de la journée comptable et permission exacte de clôture non spécifiés. D17–D26 restent proposées.

### 3.2 EXT04 — CNAM, conventions et assurances

- La source v1.0 de 847 lignes est désormais retrouvée et son SHA-256 vérifié.
- La copie courante fait 855 lignes et comporte les clarifications PO postérieures : D44 option B, remboursement par l'assuré et conventions privées dans le périmètre V1, aucune convention active par défaut, tiers payant CNAM/mutuelles hors V1.
- Le contrôle de provenance confirme une copie dérivée et actualisée, pas une reproduction exacte de la source.
- La source historique contient des workflows, modèles de données, permissions et tests de tiers payant ; ils doivent tous être relus à travers D6/D37/D44 et l'addendum EXT04 v0.65. Les tests restent des spécifications.
- R23–R33 restent ouverts. La présence d'une source historique ne vaut pas validation juridique, conventionnelle ou réglementaire.

### 3.3 EXT05 — annulations, retours et délégations

- La source v1.0.7 de 917 lignes et son SHA-256 sont confirmés.
- La copie courante fait 826 lignes. Les audits v0.60 et v0.66 ont déjà réconcilié plusieurs éléments : D61/D66 caduques, D74/D75 arbitrées, décision PO du 20/11 sur les opérations propres et clarification du 29/11 réservant la gestion locale des délégations à l'ADMIN-PHARMACIEN titulaire.
- Ces réconciliations ciblées ne démontrent pas que tous les détails de la source v1.0.7 ont été repris. Une comparaison exhaustive des sections reste nécessaire avant de déclarer EXT05 intégralement réconciliée.
- R34–R41 restent ouverts ; aucune validation réglementaire externe n'est acquise.

### 3.4 EXT06 — gouvernance, catalogue, services et finance

- La source v1.1.6 de 1 711 lignes est retrouvée ; elle contient déjà le cadre D72–D86 (notamment D73, D75, D78, D80, D82–D86), mais avec les statuts et formulations de son époque, antérieurs aux clarifications PO de fin novembre.
- La copie courante de 1 109 lignes a été mise à jour dans GitHub les 27–29/11 pour refléter la matrice PO v1.3.5, D72–D86, la clarification TVA et les exclusions CNAM/mutuelles en V1.
- La copie courante est donc la référence publiée pour les décisions PO postérieures, mais elle n'est **pas une reprise intégrale** de la source v1.1.6.
- Plusieurs blocs structurants de la source v1.1.6 ne figurent pas comme sections distinctes dans la copie actuelle : compatibilité multi-officines (§1.4, §5.11), workflow W4-D détaillé (le résumé W4/D73 est présent), W14–W15 (exceptions comptables et cycle des brouillons) ; W16 n'est pas repris comme workflow autonome, mais ses conditions D75 essentielles figurent déjà au §5.2. S'ajoutent le modèle M20 détaillé et le cycle de vie des écritures, la couche métriques, l'analyse de rentabilité, les règles d'immutabilité/idempotence/atomicité, les exceptions comptables, ainsi que les groupes de tests S-ACC, S-EXC, S-MET, S-MOF et S-RNT.
- Il s'agit d'un **écart de couverture documentaire constaté par comparaison des plans et titres**, pas d'une preuve d'absence de fonctionnalité dans le logiciel. L'équivalence éventuelle de certains éléments dans d'autres sections de la copie doit être vérifiée avant tout transfert.
- La copie actuelle ne doit pas être remplacée par v1.1.6 : la source contient déjà le cadre D72–D86, mais précède la matrice PO v1.3.5 courante, la clarification TVA du 27/11 et INC-06 option B. Il faut transférer sélectivement les éléments encore pertinents, sans réintroduire les statuts ou formulations historiques contraires aux clarifications PO postérieures.

## 4. Registre réglementaire R1–R55 retrouvé dans la même archive

La même archive contient `docs/REGISTRE_POINTS_OUVERTS_PHARMOS_v1.2.13.md` :

- taille : 72 086 octets ; 480 lignes ;
- SHA-256 : `5bd149551ce4d4ba7cfa1bb485d74f0cf8e0257b414b81025d557b29d7e65313` ;
- version : 1.2.13 du 11/11/2026 ; correctif annoncé comme terminologique uniquement, sans changement de règle, statut ou identifiant.

Une copie de consultation normalisée est maintenant publiée dans `01_CONCEPTION/REGISTRE_POINTS_OUVERTS_PHARMOS_v1.2.13.md` (479 lignes de contenu source, 481 lignes au total avec l'en-tête de provenance). Elle n'est pas garantie octet pour octet identique à la source archivée (480 lignes ; SHA-256 ci-dessus) ; l'archive complète reste la preuve d'intégrité.

Le registre comporte 55 points réglementaires R1–R55, 8 points documentaires PD-01 à PD-08, 14 arbitrages ARB-01 à ARB-14 et 13 prototypes PT-01 à PT-13. Ses totaux historiques sont 90 points : 89 ouverts et 1 fermé (ARB-02).

### 4.1 État des R

Les 55 points R sont indiqués **OUVERTS** dans la source v1.2.13. Leur répartition est :

| Plage | Origine | Domaine | Statut historique |
|---|---|---|---|
| R1–R22 | EXT03 v1.1 | Ordonnances, données de santé, retours, OCR, dispensation, droits, réidentification, IA | 22 ouverts |
| R23–R33 | EXT04 | Tiers payant, conventions, pièces, données assureurs, facturation, comptabilité | 11 ouverts |
| R34–R41 | EXT05 | Retours, réglementés, délégations, avoirs, remboursements, conservation | 8 ouverts |
| R42–R51 | EXT06 v1.1 | Catégories, référentiels, TVA, comptabilité, services, gouvernance, paie, prix | 10 ouverts |
| R52–R55 | Ajouts v1.2 | Accès éditeur/journal plateforme, suppression des données, services nominatifs, responsabilités On-Prem | 4 ouverts |
| **Total** | | | **55 ouverts** |

### 4.2 Effet des arbitrages PO postérieurs — aucun R fermé

- **INC-06 / D6-D37-D44** : le périmètre V1 est désormais clarifié (remboursement par l'assuré et conventions privées ; aucune convention active par défaut ; tiers payant CNAM/mutuelles hors V1). Cela ne clôt pas les questions juridiques/conventionnelles R23–R33.
- **TVA / R44** : le champ existe sur chaque produit ; 7 % est le préremplissage opérationnel tunisien ; le titulaire peut modifier le taux par produit, y compris 0 %, avec historisation et taux figé sur la vente. Cela ne valide pas les taux légaux applicables par catégorie : R44 reste ouvert.
- **D72 / R52** : la gouvernance du SUPERADMIN APEX et de l'ADMIN local est précisée ; le statut juridique de l'éditeur, les conditions contractuelles d'accès, le journal plateforme et sa conservation restent à instruire.
- **D78 / R54** : le périmètre métier du registre de services est limité (type d'opération, nom du client, date ; pas de dossier clinique) ; base légale, information, qualification éventuelle de donnée de santé et durée de conservation restent ouvertes.
- **D3 / R55** : l'isolation physique par base de pharmacie est arbitrée ; la répartition contractuelle des responsabilités On-Prem (perte de données, sécurité, mises à jour) reste ouverte.
- **D74 / D75 / R34–R41** : les règles métier de réintégration et de fenêtre calendaire sont précisées ; elles ne remplacent pas les validations réglementaires sur les retours, annulations, remboursements, délégations et conservation.
- **ARB-03** : son statut « OUVERT » dans le registre v1.2.13 est historique et obsolète depuis l'arbitrage INC-06 du 27/11. Ne pas réouvrir l'arbitrage de périmètre ; conserver le fichier historique intact.

Les validations externes de travail `VEF-01` à `VEF-13` sont déclarées **NON OBTENUES** dans le registre historique. Elles ne doivent pas être confondues avec les points R et aucun résultat de validation officielle ne peut être présumé.

## 5. Actions documentaires proposées — sans arbitrage nouveau

| ID | Action | Portée |
|---|---|---|
| SRC-01 | Conserver la preuve d'intégrité de l'archive complète et la distinguer du miroir 42 fichiers | Traçabilité |
| SRC-02 | Compléter la réconciliation exhaustive EXT02 v1.0.6 → copie courante | Comparaison de contenu ; QPF-19 reste ouvert |
| SRC-03 | Comparer EXT04 v1.0 à la copie option B et annoter précisément les changements postérieurs | Réconciliation documentaire ; R23–R33 restent ouverts |
| SRC-04 | Comparer intégralement EXT05 v1.0.7 à la copie courante, au-delà des points déjà traités | Réconciliation documentaire ; R34–R41 restent ouverts |
| SRC-05 | Réconcilier sélectivement les blocs EXT06 v1.1.6 absents de la copie actuelle, en préservant D72–D86 et INC-06 | Couverture documentaire ; aucun GO technique |
| SRC-06 | Rendre accessible dans le dépôt le registre R1–R55 historique ou un successeur courant clairement identifié | Traçabilité ; ne pas présenter v1.2.13 comme courant |
| SRC-07 | Créer une matrice de suivi R1–R55 / VEF-01–13 avec sources officielles, dates, responsables et critères de clôture | Gouvernance réglementaire ; aucun R fermé sans preuve officielle |

Ces actions ne créent aucun statut D, aucun arbitrage, aucune validation réglementaire et aucune autorisation technique.

## 6. Limites et interdictions

- Le registre v1.2.13 est une source historique du 11/11, non un registre courant après les décisions PO des 17–29/11.
- Les sources EXT02/EXT04/EXT05/EXT06 sont des propositions historiques ; elles ne sont pas des preuves d'implémentation.
- Les matrices de tests présentes dans les extensions restent des spécifications tant qu'un rapport d'exécution n'est pas disponible.
- Aucune mise à jour de code, schéma, test, migration, build, déploiement, DEMO, service, PM2, systemd ou système n'a été effectuée ni autorisée.
- PR-0 STOCK reste **NON VALIDÉ** ; la phase 2 reste **SUSPENDUE**.

---
**Fin de l'addendum de provenance et de réconciliation.**
