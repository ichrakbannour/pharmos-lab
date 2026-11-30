# Cadre contractuel et cahier des charges préparatoire — audit de sécurité et sous-traitance PHARM’OS

**Date du contrôle documentaire :** 30/11/2026  
**Statut :** document préparatoire non contractuel, non soumis au PO pour arbitrage juridique, non approuvé et non émis en consultation.  
**Périmètre :** exigences contractuelles à distinguer pour (A) les prestataires traitant des données de santé pour le compte d'une pharmacie, (B) l'hébergement de données de santé, (C) une mission d'audit cyber ANCS et (D) l'audit de sécurité demandé dans le cadre INPDP n°4/2018.  
**Limites :** aucune revue de contrats réels, aucun audit technique, aucune sélection de fournisseur, aucun contact, aucun devis ni engagement.

## 1. Sources contrôlées et hiérarchie

### 1.1 Sources institutionnelles

1. **Décision INPDP n°4 du 5 septembre 2018**, texte arabe complet retrouvé sur le domaine du Ministère de la Justice : https://mjs.tn/images/pdf/archive/9.pdf. Les articles 2–3, 7–8, 13–16 et 17–27 sont particulièrement pertinents pour les traitements officinaux, les sous-traitants, l'hébergement, la sécurité, l'audit, les communications et les transferts. Le champ de l'article 2 inclut explicitement les pharmaciens et pharmacies.
2. **Boîte à outils INPDP / Conseil de l'Europe 2021**, https://www.inpdp.tn/bos.pdf, notamment pages imprimées 20–26 (sections pharmaciens et stockage/transfert). Elle présente une grille opérationnelle de contrat de sous-traitance et de sécurité ; c'est un guide de sensibilisation, non une décision réglementaire autonome.
3. **Décret-loi n°2023-17 du 11 mars 2023**, articles 6–8 et 27–30, et **arrêté du 12 septembre 2023** sur les critères d'audit et le suivi : voir l'addendum cybersécurité associé.
4. **ANCS — cadre réglementaire de l'audit**, https://www.ancs.tn/audit-reglementaire : catégories assujetties, seuls auditeurs certifiés habilités, indépendance et assistance à la préparation du cahier des charges.
5. **Code d'éthique professionnelle ANCS — personnes morales**, date 19/06/2025, https://www.ancs.tn/sites/default/files/2025-08/Code-ethique-PM-v2025.pdf.
6. **Code d'éthique professionnelle ANCS — personnes physiques**, date 19/06/2025, lien à confirmer sur la page officielle de certification.
7. **Référentiel ANCS d'audit SSI v3.0**, date 11/09/2023, https://www.ancs.tn/sites/default/files/refancs/Referentiel-Audit.pdf. La version courante au jour d'une mission doit être confirmée.

### 1.2 Distinction de force et de portée

- La décision INPDP n°4/2018 et le décret-loi 2023-17 sont des textes normatifs à analyser selon leur champ et leur version en vigueur.
- Le code d'éthique ANCS fixe les règles professionnelles applicables aux auditeurs habilités.
- La boîte à outils INPDP/Conseil de l'Europe explicite des clauses et bonnes pratiques recommandées aux professionnels ; elle ne remplace ni la décision n°4/2018 ni un contrat approuvé.
- Les clauses proposées ci-dessous sont une base de préparation. Elles ne sont ni un modèle officiel INPDP/ANCS, ni une validation juridique, ni une décision PO.

## 2. Quatre relations à ne pas confondre

| Relation | Parties à identifier | Objet | Preuve / condition à vérifier |
|---|---|---|---|
| Sous-traitance de données personnelles | Chaque pharmacie responsable du traitement et chaque prestataire agissant pour son compte ; rôles de l'éditeur et des prestataires à qualifier | Accès, maintenance, traitement, support, sauvegarde, exploitation | Contrat de sous-traitance et instructions ; obligations des articles 7, 13–16 de la décision n°4/2018 selon le rôle |
| Hébergement de données de santé | Responsable(s) de traitement, hébergeur, éventuels sous-traitants ultérieurs | Conservation/stockage des données de santé | Conditions de l'article 16, qualification/agrément santé, localisation en Tunisie, consentement et contrat approuvé par l'INPDP |
| Audit cyber ANCS | Organisme assujetti et cabinet/personnes physiques habilités | Audit réglementaire périodique du système d'information | Assujettissement art.6, auditeur certifié valide, référentiel ANCS, plan, rapport et obligations de remise |
| Audit sécurité santé INPDP | Responsable du traitement concerné et auditeur compétent | Rapport d'audit informatique à joindre à la demande d'autorisation INPDP | Article 14 décision n°4/2018, cahier des charges conjoint INPDP/ANCS/INEAS et exigences applicables à confirmer |

**Règle de prudence :** l'existence d'un contrat de sous-traitance ne vaut pas agrément d'hébergeur santé ; un label N-Cloud/G-Cloud ne vaut pas agrément santé ; l'habilitation ANCS d'un auditeur ne démontre pas à elle seule sa compétence pour établir le rapport exigé par l'article 14 INPDP ; un audit ANCS ne remplace pas automatiquement l'audit santé et inversement.

## 3. Clauses minimales à examiner dans un contrat de sous-traitance

La boîte à outils INPDP/Conseil de l'Europe énonce que le contrat de sous-traitance doit notamment préciser que le prestataire :

1. ne traite les données personnelles que sur instruction du responsable ;
2. fait signer des engagements de confidentialité à son personnel ;
3. met en œuvre les mesures de sécurité requises ;
4. ne recourt pas à un sous-traitant ultérieur sans autorisation écrite préalable ;
5. coopère avec le responsable pour les demandes des personnes concernées ;
6. supprime ou restitue l'ensemble des données personnelles à la fin de la prestation ;
7. collabore aux audits.

Ces sept éléments sont repris ici comme socle de rédaction issu du guide institutionnel ; leur formulation finale, leur articulation avec la décision n°4/2018 et les obligations propres à chaque partie doivent être validées juridiquement.

### 3.1 Compléments contractuels recommandés pour PHARM’OS

| Clause | Contenu à inscrire dans le projet de contrat | Preuve attendue |
|---|---|---|
| Parties et rôles | Identité juridique de chaque pharmacie, éditeur, hébergeur, support, sauvegardeur, prestataire OCR/IA et autres sous-traitants ; rôle réel de chacun | Registre des traitements et schéma des flux cohérents |
| Instructions | Finalités, catégories de données, opérations permises, personnes autorisées, instructions écrites et procédure de modification | Annexe d'instructions signée |
| Confidentialité | Engagement individuel, formation, sanctions internes, secret professionnel si applicable, accès selon besoin d'en connaître | Engagements et registre des habilitations |
| Sous-traitance ultérieure | Liste exhaustive, pays, services, accès ; autorisation écrite préalable du responsable avant ajout/remplacement | Registre des sous-traitants et autorisations |
| Localisation | Pays/région des bases, stockage objet, sauvegardes, réplications, journaux, cache, télémétrie, support et administration | Annexe de localisation et flux, mise à jour avant changement |
| Hébergement santé | Vérification de l'agrément/qualification de l'hébergeur selon art.16, périmètre couvert, contrat d'hébergement approuvé INPDP, consentement et accès limité | Décision/agrément, contrat approuvé, preuve consentement ; aucune équivalence par label cloud |
| Sécurité | Contrôle d'accès, authentification, chiffrement, journalisation, sauvegardes, restauration, vulnérabilités, correctifs, sécurité physique, continuité et reprise | Annexes techniques, attestations et rapports de contrôle |
| Incidents | Notification au responsable sans délai contractuel excessif, informations minimales, coopération, conservation des preuves, mises à jour régulières | Procédure d'incident et journal de notification |
| Droits des personnes | Assistance pour accès, rectification, opposition, retrait/consentement, effacement ou autres demandes applicables | SLA de traitement des demandes |
| Audit et contrôle | Droit d'audit documentaire et sur site, accès aux éléments pertinents, coopération et plan de correction ; protection des autres clients | Clause d'audit et rapports indépendants |
| Réversibilité | Export dans un format exploitable, restitution, transfert contrôlé, suppression des copies, sauvegardes et données dérivées selon calendrier légal/contractuel | PV de réversibilité et attestation de suppression |
| Conservation | Durées définies par finalité et catégorie ; suspension en cas d'obligation de conservation ; interdiction de conservation indéfinie par défaut | Matrice de conservation et journal de destruction |
| Responsabilité | Répartition des responsabilités, plafonds et exclusions compatibles avec la gravité des données, assurance, indemnisation et recours | Clauses relues par conseil compétent |
| Changements | Notification préalable des changements d'architecture, région, sous-traitants, outils, accès distants ou conditions de sécurité | Procédure de gestion des changements et approbations |

### 3.2 Points spécifiques à PHARM’OS à ne pas laisser implicites

Le contrat devra couvrir explicitement, si ces composants sont effectivement retenus :

- SaaS : plan de contrôle, instance, bases distinctes par pharmacie, stockage objet, sauvegardes, réplications et observabilité ;
- On-Prem : serveur local, accès support, télémaintenance, sauvegardes externes, mises à jour et reprise ;
- documents/scans d'ordonnances, clés de stockage, OCR et files de traitement ;
- comptes d'administration, accès de support, sous-traitants, accès depuis l'étranger et gestion des clés ;
- journaux, exports, caches, environnements de test, données pseudonymisées et données de démonstration ;
- IA : données envoyées, fournisseur, région, rétention, réutilisation, journaux et interdiction d'envoyer des données nominatives de patients hors périmètre autorisé.

Cette liste est une grille de périmètre à confronter à l'architecture réellement déployée ; elle ne prouve pas que chacun de ces composants existe ou est activé.

## 4. Cahier des charges préparatoire d'un audit cyber ANCS

### 4.1 Conditions préalables

Avant toute consultation :

1. déterminer par écrit quelle entité est assujettie à l'article 6 du décret-loi n°2023-17 ;
2. fixer le système d'information, les sites, services, réseaux, environnements et périodes concernés ;
3. obtenir la version courante du référentiel ANCS et le modèle de rapport ;
4. vérifier dans la liste ANCS la validité actuelle de la personne morale et des experts nommément affectés ;
5. obtenir la déclaration d'indépendance couvrant les deux années précédentes et les liens avec l'éditeur, APEX, les pharmacies et les fournisseurs ;
6. confirmer l'expérience des auditeurs sur SaaS, On-Prem, cloud, multi-tenant, données de santé, bases, sauvegardes, sécurité applicative et exploitation ;
7. définir les règles de confidentialité, de stockage, de transfert et de destruction des preuves.

### 4.2 Clauses essentielles du marché d'audit

| Sujet | Exigence à contractualiser |
|---|---|
| Objet | Audit indépendant de sécurité du SI selon le périmètre approuvé, sans mission de conception, mise en œuvre ou maintenance concomitante |
| Habilitation | Certificats ANCS valides de la personne morale et des experts affectés ; notification de toute suspension ou changement de statut |
| Indépendance | Déclaration de non-intervention sur les composants du système pendant les deux années précédentes ; déclaration de conflits et mise à jour continue |
| Équipe | Noms, fonctions, CV, habilitations, responsabilités ; remplacement uniquement après approbation de l'audité |
| Périmètre | Inventaire précis des composants, environnements, sites, flux, interfaces, fournisseurs et exclusions |
| Méthode | Référentiel ANCS applicable, méthodes, critères, échantillonnage et justification ; approbation préalable des changements de périmètre |
| Tests intrusifs | Scénarios, cibles, fenêtre, limites, sauvegarde, conditions d'arrêt, contacts d'urgence, autorisation explicite ; aucun test destructif ou en production sans autorisation spécifique |
| Outils cloud | Aucun outil d'audit basé sur le cloud sans accord formel préalable de l'audité ; préciser fournisseur, région, données transmises et rétention |
| Données de santé | Priorité aux données synthétiques ; accès nominatif exceptionnel, minimisé, tracé, limité et autorisé ; aucun transfert hors Tunisie présumé licite |
| Preuves | Identifiant, source, horodatage, empreinte, niveau de sensibilité, chaîne de conservation, accès restreint |
| Incidents graves | Alerte immédiate selon les obligations du code d'éthique et procédure contractuelle ; coordination avec l'audité et autorités selon les obligations légales |
| Livrables | Rapport complet signé, synthèse dirigeant, constats priorisés, preuves, limites, exclusions, plan de remédiation et avis de clôture des réserves |
| Revue contradictoire | Droit de corriger les erreurs factuelles, sans droit de supprimer un constat indépendant ; désaccords consignés |
| Suivi | Vérification des corrections dans une mission distincte ; pas d'auto-validation de travaux conçus ou mis en œuvre par l'auditeur |
| Confidentialité | Rapport et preuves protégés au niveau requis ; destinataires nommés, chiffrement, conservation limitée et destruction attestée |
| Responsabilité | Responsabilité pour dommages causés par l'intervention, assurance, règles de notification et recours |

### 4.3 Périmètre minimum proposé pour le système PHARM’OS

| Domaine | Objets à examiner si présents dans le périmètre réel |
|---|---|
| Gouvernance | Politique de sécurité, responsabilités, risques, fournisseurs, gestion des changements |
| Identités et accès | Comptes privilégiés, séparation pharmacie/APEX, authentification forte, révocation, accès support |
| Cloisonnement | Isolation physique/logique des pharmacies, contrôles inter-tenant, tests de séparation |
| Application | API, sessions, permissions, secrets, dépendances, journaux, vulnérabilités, intégrité des transactions |
| Données | Bases, chiffrement, clés, données de santé, pseudonymisation, exports et effacement |
| Stockage documentaire | Scans, objets, liens, métadonnées, antivirus, contrôle d'accès, suppression |
| Hébergement | Sites, régions, sous-traitants, services cloud, consoles et accès d'administration |
| Sauvegarde/continuité | Copies, immutabilité, séparation, chiffrement, tests de restauration, PCA/PRA |
| Réseau | Segmentation, exposition Internet, filtrage, VPN, télémaintenance et accès distants |
| Supervision | Journaux, alertes, horodatage, détection, conservation et accès aux logs |
| Développement | Dépôts, CI/CD, revues, signatures, artefacts, environnements de test et gestion des secrets |
| Exploitation | Correctifs, incidents, vulnérabilités, changements, capacité, résilience |
| Physique | Datacenter, accès locaux, alimentation, environnement et prestataires |

La liste sert à établir le champ et les preuves, non à annoncer qu'un audit est déjà requis ni qu'une infrastructure donnée est conforme.

## 5. Exigences déontologiques ANCS confirmées pour les personnes morales

Le code ANCS du 19/06/2025 applicable aux personnes morales précise notamment :

- confidentialité des informations d'audit, preuves, constats et rapports, protégés au minimum au niveau « Diffusion Restreinte » ;
- impartialité, indépendance et prévention des situations affectant le jugement ;
- interdiction d'auditer un système auquel le cabinet a participé à l'élaboration, la mise en œuvre ou l'entretien au cours des deux années précédant la mission ;
- compétence sur l'environnement et les technologies audités, CV exacts et à jour ;
- responsabilité du cabinet pour les dommages éventuels causés pendant l'audit ;
- accord formel préalable de l'audité avant tout outil d'audit basé sur le cloud ;
- présentation de l'équipe lors de la réunion d'ouverture, remplacement soumis à approbation ;
- périmètre et méthode d'échantillonnage approuvés par l'audité ;
- plan détaillé de mission, particulièrement pour les tests intrusifs, et PV signé pour les interventions sur site.

**Conséquence PHARM’OS :** un cabinet qui a développé, intégré, exploité, maintenu ou corrigé des composants du système dans les deux années précédant l'audit ne doit pas être retenu pour l'audit réglementaire ANCS de ces composants. La vérification doit couvrir le cabinet et les experts affectés, et être actualisée jusqu'à la fin de mission.

## 6. Dossier de vérification avant toute sélection

| Pièce | Qui la fournit | Contrôle |
|---|---|---|
| Liste ANCS officielle à jour | ANCS / cabinet | Date, certificat, statut, réserves, champ |
| Certificat et situation actuelle | Cabinet / ANCS | Validité confirmée à la date de contractualisation |
| Identité des experts | Cabinet | Concordance exacte avec la liste |
| CV et expériences | Cabinet | SaaS, cloud, santé, multi-tenant, infrastructure |
| Déclaration d'indépendance | Cabinet et experts | Interventions des 24 mois précédents, liens et conflits |
| Code d'éthique accepté | Cabinet et équipe | Version applicable et engagement signé |
| Assurance professionnelle | Cabinet | Montant, exclusions, dommages pendant tests |
| Politique de protection des preuves | Cabinet | Stockage, chiffrement, accès, sous-traitants, rétention |
| Liste des outils | Cabinet | Versions, licences, télémétrie, cloud, régions |
| Méthodologie et plan | Cabinet | Périmètre, échantillonnage, fenêtres, tests intrusifs |
| Références clients vérifiables | Cabinet | Expérience comparable, sans divulguer de données confidentielles |
| Modèle de rapport | ANCS / cabinet | Conforme au modèle officiel et exigences applicables |

Une liste ANCS datée ne suffit pas à elle seule à confirmer le statut actuel : une vérification à la date du marché reste nécessaire. La liste personnes morales retrouvée porte la date du 17/04/2026 ; le fichier personnes physiques précédemment récupéré porte une date interne du 11/09/2023, dont l'actualité nominative n'est pas établie.

## 7. Points qui restent à faire arbitrer ou confirmer

1. Entité(s) responsable(s) de traitement et répartition exacte des rôles entre titulaire de pharmacie, éditeur PHARM’OS, hébergeur, support et sous-traitants.
2. Application de l'article 16 à chaque forme de stockage, sauvegarde, réplication, accès support et maintenance à distance.
3. Cahier des charges conjoint INPDP/ANCS/INEAS, liste d'hébergeurs qualifiés et décisions individuelles d'agrément.
4. Périmètre et modalités de l'audit informatique article 14 INPDP, distinct de l'audit ANCS.
5. Assujettissement au décret-loi 2023-17 de l'éditeur SaaS, des pharmacies clientes et des prestataires, acteur par acteur.
6. Liste personnes physiques ANCS actualisée et version courante du référentiel ANCS.
7. Compétence juridique locale pour finaliser les contrats, consentements, autorisations, durées et transferts.

Aucune de ces questions n'est tranchée dans le présent document. Elles ne changent aucun statut D/R/VEF/ARB/A-PRO ni aucun GO.

## 8. Actions de suivi proposées

| Réf. | Action | État |
|---|---|---|
| CTR-01 | Établir la cartographie contractuelle des responsables et sous-traitants par pharmacie et par service | À instruire, architecture réelle non vérifiée |
| CTR-02 | Préparer un projet de contrat de sous-traitance reprenant le socle INPDP | Non rédigé comme contrat, présent document = matrice |
| CTR-03 | Obtenir les pièces officielles d'agrément santé et le contrat d'hébergement approuvé INPDP | Non obtenues |
| CTR-04 | Qualifier l'assujettissement cyber de chaque entité | Non qualifié |
| CTR-05 | Obtenir liste ANCS personnes physiques actuelle et statut actuel des personnes morales | À confirmer |
| CTR-06 | Vérifier indépendance et compétences de tout cabinet envisagé | Aucun cabinet envisagé ou sélectionné |
| CTR-07 | Obtenir le référentiel ANCS courant et les termes de référence applicables | Version 3.0 récupérée, actualité à confirmer |
| CTR-08 | Faire valider les projets de contrats et cahiers des charges par conseil compétent et PO | Non soumis, non approuvé |

## 9. Garde-fous et état de la mission

- Document préparatoire uniquement : aucune consultation, mise en concurrence, demande de prix ou commande.
- Aucun auditeur ou hébergeur n'est sélectionné, recommandé ou déclaré conforme.
- Aucun contrat n'est rédigé pour signature, soumis ou approuvé.
- Aucun contact avec l'ANCS, l'INPDP, l'INEAS, un cabinet, un hébergeur ou une pharmacie.
- Aucune donnée patient, donnée PHARM’OS ou preuve opérationnelle transmise.
- Aucun audit, test, scan, test d'intrusion, build, prototype, correctif, migration, déploiement, service ou opération DEMO exécuté.
- Aucun statut D/R/VEF/ARB/A-PRO, aucun GO P0/GO STOCK et aucune décision PO modifiés.

**Conclusion :** le cadre contractuel doit être séparé en trois dossiers opérationnels — sous-traitance/hébergement santé, audit cyber ANCS et audit santé INPDP. Le socle de clauses est maintenant cartographié, mais il ne peut devenir un contrat ou un cahier des charges final qu'après qualification des acteurs, obtention des preuves d'agrément et validation juridique/PO.
