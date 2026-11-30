# Matrice de correspondance — référentiel ANCS v3.0 et preuves documentaires PHARM’OS

**Date :** 30/11/2026  
**Référentiel :** ANCS, Référentiel d’Audit de la Sécurité des Systèmes d’Information, version 3.0, 11/09/2023, 101 pages.  
**Statut :** analyse documentaire, non audit, non certification et non validation de conformité.

## 1. Référentiel et méthode

Le PDF officiel ANCS identifie explicitement la version 3.0 du 11/09/2023, mise à jour après le décret-loi 2023-17 et l'alignement sur ISO/IEC 27002:2022. Son domaine d'application est limité aux organismes soumis à l'obligation d'audit au titre du décret-loi et de ses textes d'application. La page institutionnelle ANCS renvoie actuellement au référentiel sans afficher de version dans le lien visible ; v3.0 est donc la dernière version datée contrôlée ici, sans conclure qu'une version ultérieure n'existe pas. Sources : https://www.ancs.tn/sites/default/files/refancs/Referentiel-Audit.pdf ; https://www.ancs.tn/fr/audit-reglementaire.

Le référentiel distingue la conformité documentaire de la conformité des pratiques réellement observées. L'audit réglementaire ne se limite pas à examiner une politique de sécurité : l'auditeur vérifie aussi les pratiques. Il couvre quatre domaines : organisationnel, personnes, physique et technologique.

**Légende :**
- **D** : exigence ou architecture cible documentée dans PHARM’OS.
- **A** : décision ou règle de conception consignée.
- **P** : preuve opérationnelle absente du corpus examiné.
- **N** : politique, procédure, fiche ou inventaire non retrouvé comme document approuvé.
- **NC** : non contrôlé techniquement.

Une exigence en conception n'est jamais assimilée à une preuve d'exécution.

## 2. Documents PHARM’OS examinés

- 01_CONCEPTION/ADDENDUM_CONCEPTION_V1_2_1_RECONCILIATION_SECURITE_ET_OPTION_B_20261128.md
- 05_ARCHITECTURE/CLARIFICATION_ARCHITECTURALE_D3_PHARMOS_v1.0.md
- 05_ARCHITECTURE/ARCHITECTURE_CIBLE_PHARMOS_RECOMMANDATION_v1.0.md
- 05_ARCHITECTURE/RAPPROCHEMENT_ARB01_AJUR01_PT13_ET_DECISIONS_PO_20261130.md
- 03_RAPPORTS_AUDIT/CARTOGRAPHIE_DOCUMENTAIRE_TRAITEMENTS_DONNEES_SANTE_PHARMOS_20261130.md
- 03_RAPPORTS_AUDIT/ADDENDUM_DECISION_INPDP_N4_2018_DONNEES_SANTE_HEBERGEMENT_20261130.md
- 03_RAPPORTS_AUDIT/CADRE_CONTRACTUEL_ET_CAHIER_CHARGES_FUTUR_AUDIT_SECURITE_PHARMOS_20261130.md
- 03_RAPPORTS_AUDIT/DOSSIER_SOURCES_PROTECTION_DONNEES_R1_R10_R16_R20_R22_R52_R53_R55_20261130.md

La conception v1.2.16 a été identifiée dans l'archive et son existence/empreinte documentées séparément. Elle n'a pas été importée ici comme source autonome. Les constats restent donc bornés aux fichiers effectivement lus dans le dépôt et aux rapports de rapprochement.

## 3. Correspondance par contrôles ANCS

| Référence ANCS | Attente | Éléments PHARM’OS retrouvés | État et preuves manquantes |
|---|---|---|---|
| §6 — dossier documentaire | PSI approuvée ; politiques spécifiques ; procédures ; fiches RSSI/personnel ; matrice de flux ; schémas SI ; inventaire matériel/logiciel | Architecture cible, clarification D3, addendum sécurité, cartographie santé | **D partiel / N / P** : principes présents, mais aucune PSI globale approuvée, bibliothèque complète de politiques, manuel de procédures, fiche RSSI, matrice exhaustive des flux réels ou inventaire d'actifs exploités démontré |
| 5.1–5.3 — gouvernance | Politique approuvée/communiquée, responsabilités sécurité, séparation des tâches | Séparation Super Admin APEX / administrateur pharmacie ; pouvoirs APEX limités par conception ; moindre privilège | **D / P** : règle de conception présente ; nominations, fiches de poste, comités, communications et revues périodiques absents |
| 5.9–5.14 — actifs, classification, transfert | Inventaire et propriétaires ; classification ; règles et accords de transfert | Cartographie conceptuelle des catégories, modules, destinataires et emplacements envisagés | **D partiel / N / P** : pas d'inventaire réel, classification approuvée, matrice complète de flux, contrats ou preuves de chiffrement des transferts |
| 5.19–5.23 — fournisseurs/cloud | Responsabilités client/fournisseur, exigences cloud, garanties, incidents, sortie du cloud, contrats | Rapport contractuel préparatoire ; fournisseurs, régions, sous-traitants et accès à qualifier | **D partiel / N / P** : pas de registre complet fournisseurs, contrats exécutés, garanties indépendantes, revue des sous-traitants, procédure incident fournisseur ou plan de sortie vérifié |
| 5.15–5.18 — accès/identités | Attribution par rôle, authentification, droits privilégiés, expiration, revue | Évaluation serveur depuis session authentifiée et contexte pharmacie ; comptes d'administration distincts ; MFA TOTP exigée | **D / A partiel / P / NC** : règles décrites, mais matrice réelle des comptes, tests API, preuves MFA, révocations, revue des privilèges, journaux et tests inter-pharmacies non fournis |
| 5.23 — services cloud | Responsabilités client/fournisseur, exigences de sécurité, garanties, incidents et stratégie de sortie | Architecture SaaS cible et matrice contractuelle préparatoire | **D partiel / P / NC** : aucune preuve de contrat cloud signé, garanties du fournisseur, procédure d'incident, plan de sortie ou répartition effective des responsabilités |
| 8.8–8.9 — vulnérabilités/configuration | Inventaire versions, veille, audits techniques, correctifs approuvés/tracés, configurations sécurisées | Exigences génériques dans le cadre contractuel et audit préparatoire | **N / P / NC** : aucun registre d'actifs/version, rapport de vulnérabilité, historique de correctifs, baseline ou preuve de revue technique dans ce lot |
| 8.13 — sauvegardes | Politique, objets, fréquence, emplacements, protection, restauration, synchronisation, rétention, responsabilités, tests | Sauvegarde indépendante par base prévue ; planifiée et manuelle ; manifeste/hash ; restauration d'une pharmacie exigée | **D / P / NC** : un test historique sur environnement à pharmacie unique est documenté ; cela ne prouve pas la restauration isolée en multi-pharmacies ni l'efficacité actuelle |
| 8.15 — journalisation | Politique couvrant applications, bases, systèmes et équipements ; protection, stockage, analyse | Journaux sensibles chaînés et contrôles d'immutabilité exigés ; traçabilité APEX prévue | **D / P / NC** : politique formelle, événements, durées, intégrité vérifiée, centralisation, alertes, horodatage et revues réelles non démontrés |
| 8.24 — cryptographie | Politique d'utilisation, protection au repos/en transit, gestion des clés | Volume chiffré côté hébergeur et sauvegardes chiffrées par clé propre à l'officine comme cible ; absence de chiffrement natif du fichier SQLite vivant signalée | **D / A partiel / P / NC** : aucune preuve de chiffrement réel, inventaire/rotation/récupération/révocation des clés ou contrôles d'accès aux clés ; gestion/séquestre encore ouverts |
| 8.26–8.29 — applications/développement | Exigences sécurité, authentification/autorisation, chiffrement, validation entrée/sortie, développement sécurisé, tests | Contrôle serveur des droits, séparation des accès, CSRF/CSP, limitation de débit et journalisation exigés en conception | **D / P / NC** : pas de rapports de tests sécurité applicatifs, revue de code, inventaire dépendances, pipeline sécurisé ou preuve d'application dans ce contrôle |
| Domaine physique | Protection locaux, datacenters, équipements, environnement et supports | Hébergement cloud et On-Prem envisagés ; exigences contractuelles proposées | **N / NC** : aucun datacenter, fournisseur, site On-Prem, contrôle d'accès physique ou rapport d'hébergement audité établi |

Références détaillées ANCS : §6, pages 4–5 ; contrôles organisationnels 5.x ; services cloud 5.23 ; contrôles technologiques 8.8, 8.13, 8.15, 8.24 et 8.26–8.29.

## 4. Constats transverses

### 4.1 D3 : séparation de bases

D3 exige une base physiquement distincte par pharmacie, SaaS et On-Prem. La clarification D3 décrit les lectures L1–L4 et souligne que le sens technique de « physiquement » reste à préciser dans le contexte d'un serveur partagé. L'architecture recommandée décrit L1 comme fichier SQLite par pharmacie ; l'exploitation multi-pharmacies simultanée et la restauration d'une seule pharmacie parmi plusieurs ne sont pas prouvées. D3 est une règle structurante, pas un certificat d'isolation effective.

### 4.2 Chiffrement et clés

La recommandation d'architecture indique un volume chiffré au niveau hébergeur et des sauvegardes chiffrées par clé propre à chaque pharmacie. Elle signale l'absence de chiffrement natif du fichier SQLite vivant dans la solution décrite et laisse la gestion/séquestre des clés à validation réglementaire/juridique. Il ne faut donc pas affirmer que les données sont effectivement chiffrées sans preuves de configuration, algorithmes, cycle de vie des clés, accès et restauration.

### 4.3 Accès APEX et support

La conception limite par défaut le Super Admin APEX à la gestion des accès et de l'instance, sans lecture/modification des données métier. Le support éditeur est décrit sans accès par défaut, avec accès temporaire et tracé. Ce sont des exigences de conception. Les journaux, contrôles d'approbation, mécanismes de session temporaire et preuves d'impossibilité d'accès ne sont pas fournis.

### 4.4 On-Prem

L'autonomie On-Prem, les sauvegardes locales, le fonctionnement sans dépendance permanente à APEX et les connecteurs distants optionnels sont des exigences. L'installation autonome, les mises à jour, les licences, la restauration, l'accès distant, les copies de sauvegarde et la sécurité physique restent à démontrer par des preuves propres à chaque pharmacie.

### 4.5 Régime santé distinct

Le référentiel ANCS ne remplace pas l'autorisation préalable INPDP, les conditions d'hébergement de l'article 16, l'audit et le cahier des charges conjoint de l'article 14 de la décision n°4/2018, ni les autorisations de communication/transfert applicables aux données de santé. Le dossier de sécurité peut alimenter le dossier INPDP, mais ne se substitue pas à ses formalités.

## 5. Dossier de preuves à construire

### Gouvernance et documentation
1. PSI approuvée par la direction de l'entité concernée.
2. Politiques spécifiques approuvées : classification, accès, transferts, fournisseurs/cloud, vie privée, conservation, sauvegardes, journaux, cryptographie, vulnérabilités, télétravail, supports et terminaux.
3. Procédures associées, historique des versions et preuves de communication/acceptation.
4. Organigramme, fiche RSSI/RSI et responsabilités sécurité ; comités et PV si requis.
5. Registre d'actifs logiciels, matériels, données, services et propriétaires.

### Architecture, données et fournisseurs
6. Schémas d'architecture SaaS/On-Prem, environnements, flux, frontières de confiance, composants et interfaces.
7. Matrice de flux exhaustive : origine, destination, données, finalité, protocole, chiffrement, pays, fournisseur, sous-traitant et accès humain.
8. Inventaire des fournisseurs cloud, stockage, sauvegarde, support, télémétrie, OCR/IA, paiement et administration.
9. Contrats, annexes sécurité, responsabilités partagées, garanties, incidents, audit, réversibilité et suppression.
10. Preuves de localisation et de configuration des services et sauvegardes.

### Contrôles techniques
11. Matrice des identités et privilèges ; authentification forte, comptes nominatifs, accès temporaires et revues.
12. Preuves d'isolation multi-pharmacies et tests de non-accès inter-tenant.
13. Politique de chiffrement et registre de clés ; preuve des données au repos/en transit, rotation, sauvegarde et récupération.
14. Politique de sauvegarde, registre, rapports d'exécution, tests de restauration et mesures RPO/RTO.
15. Politique de journalisation, événements collectés, intégrité, centralisation, durée, accès et revues.
16. Gestion des vulnérabilités, inventaire des versions, rapports techniques, correctifs, dérogations et suivi.
17. Développement sécurisé : exigences, revues, dépendances, CI/CD, artefacts, tests et critères d'acceptation.
18. Sécurité physique et continuité des datacenters et installations On-Prem.

### Preuves et suivi
19. Registre des preuves avec identifiant, propriétaire, source, date, version, empreinte, sensibilité, durée et statut.
20. Plan de traitement des écarts, responsables, échéances et vérification indépendante de clôture.

Aucune pièce n'est réputée produite par le simple fait que cette matrice la demande.

## 6. Priorisation documentaire proposée (sans décision PO)

| Priorité | Sujet | Motif |
|---|---|---|
| P0 documentaire | Cartographie réelle des entités, flux, pays, hébergeurs et sous-traitants | Conditionne les régimes INPDP, article 16, transferts et périmètre ANCS |
| P0 documentaire | Preuves d'isolation D3 et d'accès APEX/support | Données multi-officines et privilèges transverses |
| P0 documentaire | Localisation et chaîne de sauvegarde, clés et restauration indépendante | Hébergement santé, confidentialité, disponibilité et réversibilité |
| P1 documentaire | PSI, politiques, procédures, responsables et inventaires | Socle explicite §6 ANCS |
| P1 documentaire | Journaux, vulnérabilités, développement sécurisé et correctifs | Contrôles technologiques ANCS |
| P1 documentaire | Contrats cloud/sous-traitance, garanties, incidents et sortie | Contrôle fournisseur/cloud |
| P2 documentaire | Contrôles physiques et continuité par site | Dépend du modèle réel et des fournisseurs retenus |

Ces priorités organisent la collecte et ne modifient pas les priorités P0 existantes ni les décisions PO.

## 7. Actions de suivi

| Réf. | Action | État |
|---|---|---|
| ANCS-PH-01 | Identifier l'entité juridique et confirmer l'assujettissement à l'audit ANCS | Non qualifié |
| ANCS-PH-02 | Produire la matrice des flux réels et des fournisseurs | Non produite |
| ANCS-PH-03 | Rassembler PSI, politiques et procédures approuvées | Non retrouvées comme corpus approuvé |
| ANCS-PH-04 | Produire schémas SI et inventaire réel matériel/logiciel/cloud | Architecture de conception partielle seulement |
| ANCS-PH-05 | Obtenir les preuves D3 multi-pharmacies et restauration indépendante | Non établies |
| ANCS-PH-06 | Obtenir preuves réelles chiffrement, gestion des clés et sauvegardes | Non établies |
| ANCS-PH-07 | Obtenir politique et preuves de journalisation et contrôle des accès privilégiés | Exigences décrites ; preuves absentes |
| ANCS-PH-08 | Obtenir inventaire vulnérabilités, correctifs et développement sécurisé | Non établi |
| ANCS-PH-09 | Obtenir contrats cloud, responsabilités, garanties et plan de sortie | Aucun contrat examiné |
| ANCS-PH-10 | Reconfirmer version courante du référentiel ANCS et auditeur habilité avant mission | À confirmer au jour de mission |
| ANCS-PH-11 | Définir les correspondances et écarts propres à l'audit santé INPDP article 14 | Cahier conjoint et modalités non obtenus |

## 8. Conclusion

Le corpus PHARM’OS contient des exigences de sécurité précises : cloisonnement par pharmacie, limitation des pouvoirs APEX, contrôle serveur des droits, sauvegarde indépendante, MFA d'administration, gestion des secrets, journaux sensibles, chiffrement des sauvegardes, autonomie On-Prem et contrôles de restauration. Cependant, le référentiel ANCS attend des politiques et procédures approuvées, fiches de responsabilités, matrices de flux, schémas SI et inventaires ; il évalue aussi les pratiques réelles et les preuves techniques.

**Conclusion : exigences de conception présentes, dossier de preuves opérationnelles insuffisant.** Aucun pourcentage de conformité ANCS n'est attribué : l'assujettissement n'est pas définitivement qualifié, l'architecture réelle n'a pas été auditée et les pratiques n'ont pas été vérifiées. Convertir le nombre de thèmes documentés en score de conformité serait trompeur.

## 9. Garde-fous

- Aucun code, dépôt applicatif, configuration, infrastructure, compte, journal ou service n'a été inspecté.
- Aucun test, scan, test d'intrusion, build, prototype, migration, déploiement ou opération DEMO exécuté.
- Aucun fournisseur ou hébergeur n'est déclaré conforme ou agréé.
- Aucun audit ANCS ou INPDP n'est réalisé ni commandé.
- Aucun contact, demande, devis, contrat ou dépense.
- Aucun statut D1–D86, R1–R55, VEF, ARB, A-PRO, aucun GO P0/GO STOCK ni décision PO modifié.
- Ce rapport est une matrice documentaire préparatoire ; il ne constitue ni attestation, ni audit, ni avis juridique.


## 10. Références aux actions de sécurité déjà ouvertes (30/11/2026)

Les lacunes recensées dans cette matrice ne sont pas des actions nouvellement découvertes. Les sources PHARM’OS contiennent déjà les risques S-01 à S-07 dans le rapport d'audit final v1.3.3 et les actions correspondantes dans le registre v1.3.3 : A-SEC-01 à A-SEC-05 (toutes ouvertes), A-PRO-04/A-JUR-03 pour l'accès exceptionnel éditeur et A-JUR-08 pour la notification de violation. A-SEC-01 (politique de gestion des clés) et A-SEC-05 (analyse de menaces) sont des prérequis du dossier A-TEC-17 et de la validation d'architecture A-PRO-21. A-SEC-02/03/04 restent P2 ; elles ne sont pas remontées artificiellement en P0. Voir le rapport RECONCILIATION_GOUVERNANCE_SECURITE_ARCHIVE_DEPOT_ASEC01_ASEC05_20261130.md. Cette matrice ANCS n'ajoute aucun identifiant d'action et ne change aucun statut.