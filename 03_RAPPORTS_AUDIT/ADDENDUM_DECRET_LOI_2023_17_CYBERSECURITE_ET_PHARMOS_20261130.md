# Addendum — décret-loi tunisien n°2023-17 sur la cybersécurité et incidences PHARM’OS

**Date du contrôle :** 30/11/2026  
**Périmètre :** lecture documentaire du décret-loi n°2023-17 du 11 mars 2023, JORT n°26 du 11/03/2023, et rapprochement exploratoire avec les configurations SaaS/On-Prem envisagées pour PHARM’OS.  
**Nature :** analyse de sources juridiques institutionnelles, non avis juridique, non audit technique, non constat de classification ou d'assujettissement.

## 1. Source primaire et changement institutionnel

Texte français publié sur le site officiel de l'Agence nationale de la cybersécurité (ANCS) :  
https://www.ancs.tn/sites/default/files/D%C3%A9cret-loi2023_17-fr.pdf

Référence : décret-loi n°2023-17 du 11 mars 2023, JORT n°26 du 11 mars 2023, pages 534–539.

Les articles 27, 29 et 30 prévoient :
- **Art.27 :** l'Agence nationale de la cybersécurité créée par le décret-loi se substitue à l'Agence nationale de la sécurité informatique (ANSI), avec transfert de ses biens, droits et obligations.
- **Art.29 :** l'expression « Agence nationale de la sécurité informatique » est remplacée, partout où elle figure dans les textes législatifs et réglementaires, par « Agence nationale de la cybersécurité ».
- **Art.30 :** entrée en vigueur six mois après publication au JORT du 11/03/2023, soit le 11/09/2023.

**Conséquence :** la référence à l'ANSI dans l'article 14 de la décision INPDP n°4/2018 doit être lue en tenant compte de la substitution légale par l'ANCS. Le groupe institutionnel prévu pour le cahier des charges conjoint de santé est donc à vérifier aujourd'hui comme **INPDP + ANCS + INEAS**, sous réserve de tout texte ultérieur.

## 2. Périmètre d'assujettissement à l'audit cyber obligatoire

L'article 6 soumet à un système d'audit obligatoire et périodique les systèmes d'information et réseaux relevant de catégories d'organismes publics et privés, notamment :
1. opérateurs de réseaux publics de télécommunications et fournisseurs de services de télécommunications et d'Internet ;
2. entreprises dont les réseaux informatiques sont interconnectés à travers des réseaux de télécommunications ;
3. fournisseurs de services d'hébergement et d'informatique en nuage ;
4. entreprises qui procèdent au traitement automatisé des données personnelles de leurs usagers dans le cadre de la fourniture de leurs services à travers les réseaux de télécommunications ;
5. infrastructures numériques d'importance vitale.

**Incidence potentielle PHARM’OS :**
- les fournisseurs d'hébergement/cloud utilisés par PHARM’OS peuvent relever directement de la catégorie 3 ;
- l'entité qui exploite PHARM’OS SaaS pourrait relever de la catégorie 4 si les conditions exactes de cette catégorie sont réunies ;
- le statut On-Prem ne permet pas à lui seul de conclure à l'exclusion : la nature de l'entité, les réseaux, les services et les traitements doivent être analysés.

Le présent rapport ne conclut pas que l'éditeur PHARM’OS, chaque pharmacie ou chaque prestataire est assujetti. L'assujettissement exact, le périmètre et les éventuelles exemptions doivent être confirmés auprès de l'ANCS ou par un conseil compétent.

## 3. Audit périodique et obligations de suivi

- **Art.7 :** l'audit obligatoire de sécurité est réalisé par des experts exerçant conformément à la législation, au moins une fois tous les douze mois ; l'ANCS publie et met à jour la liste des experts et organismes autorisés à exercer cette activité.
- **Art.8 :** les organismes soumis remettent à l'ANCS une copie électronique protégée du rapport d'audit dans les dix jours suivant la fin des opérations ; ils doivent mettre en œuvre les recommandations du rapport.
- **Art.25 :** le texte prévoit des sanctions financières pour certains manquements des organismes concernés et classés au troisième niveau, notamment absence d'audit ou non-exécution des recommandations dans le délai prévu.

Aucun audit PHARM’OS n'a été réalisé ou commandé par cette mission. Aucun organisme n'a été classé et aucune obligation de périodicité n'est imputée à PHARM’OS sans confirmation de son assujettissement.

## 4. Labels cloud N-Cloud / G-Cloud : distinction avec l'agrément santé

Le décret-loi distingue plusieurs mécanismes :
- **Art.8 et 12 :** l'ANCS attribue, renouvelle et retire les labels « Fournisseur de services informatique en nuage gouvernemental (G-Cloud) » et « Fournisseur de services informatique en nuage national (N-Cloud) » aux fournisseurs d'hébergement, selon les conditions prévues et après avis des ministres concernés ; l'ANCS publie la liste des fournisseurs ayant obtenu un label.
- **Art.14 :** certaines catégories d'organismes visées par l'article 6 doivent héberger leurs systèmes et services électroniques gouvernementaux auprès de fournisseurs cloud labellisés.

Ces labels ne doivent pas être confondus avec :
1. la qualification/accréditation spécifique d'un hébergeur de données de santé prévue à l'article 16 de la décision INPDP n°4/2018 ;
2. le cahier des charges conjoint INPDP/ANCS/INEAS prévu à l'article 14 de cette décision ;
3. l'approbation INPDP du contrat d'hébergement de données de santé.

Un fournisseur N-Cloud ou G-Cloud ne doit donc pas être déclaré automatiquement agréé pour héberger des données personnelles de santé. La réciproque ne doit pas non plus être supposée. Les éventuels cumuls d'exigences restent à confirmer.

## 5. Articulation avec la décision INPDP n°4/2018

Deux pistes de conformité distinctes doivent être suivies :
- **Protection des données de santé :** autorisation INPDP, exigences de l'article 13, audit et référentiel de l'article 14, chargé de protection de l'article 15, hébergement santé de l'article 16.
- **Cybersécurité :** détermination de l'assujettissement à l'article 6 du décret-loi 2023-17, audit périodique par expert autorisé, remise du rapport à l'ANCS et mise en œuvre des recommandations.

Il ne faut pas présumer qu'un seul audit, un seul agrément ou un seul label répond à tous ces régimes.

## 6. Questions de qualification à adresser à l'ANCS — non envoyées

1. Un éditeur qui exploite un logiciel SaaS de gestion officinale et traite des données personnelles de ses utilisateurs par réseau de télécommunications relève-t-il de l'article 6, catégorie 4 ? Quels critères déterminent cette qualification ?
2. Un fournisseur d'hébergement/cloud hébergeant les environnements PHARM’OS relève-t-il de la catégorie 3, et quel périmètre d'audit doit-il couvrir ?
3. Quelles obligations d'audit et de remise de rapport s'appliquent à l'éditeur SaaS, au fournisseur cloud et aux pharmacies clientes, respectivement ?
4. Quelle est la liste à jour des experts et organismes autorisés à réaliser les audits obligatoires, conformément à l'article 7 ?
5. Quelle est la liste officielle à jour des fournisseurs N-Cloud/G-Cloud et quelles sont les conditions techniques applicables ?
6. Comment l'ANCS participe-t-elle désormais, en succession de l'ANSI, à l'élaboration du cahier des charges conjoint INPDP/ANCS/INEAS prévu par l'article 14 de la décision INPDP n°4/2018 ?
7. Existe-t-il une procédure d'articulation entre audit cyber du décret-loi 2023-17 et audit de sécurité requis par l'article 14 de la décision n°4/2018, sans présumer qu'ils sont interchangeables ?

## 7. Actions documentaires ouvertes

| Réf. | Action | État |
|---|---|---|
| CYB-01 | Obtenir la position écrite ANCS sur l'assujettissement éventuel de l'éditeur PHARM’OS à l'art.6(4) | Non sollicité |
| CYB-02 | Qualifier les fournisseurs d'hébergement/cloud et leurs obligations d'audit | Prestataires réels non inventoriés |
| CYB-03 | Obtenir la liste officielle ANCS des fournisseurs cloud labellisés (version 6.1 du 17/09/2026 retrouvée), vérifier le statut à jour des labels, et obtenir la liste des auditeurs/organismes autorisés | Liste cloud v6.1 obtenue ; validité à revérifier ; liste auditeurs à obtenir |
| CYB-04 | Vérifier le référentiel conjoint INPDP/ANCS/INEAS de l'art.14 décision n°4/2018 | Non retrouvé dans les sources consultées |
| CYB-05 | Définir la séparation des preuves entre audit cyber et audit santé INPDP | À instruire juridiquement |
| CYB-06 | Cartographier les systèmes, réseaux, environnements, sous-traitants, régions et flux réellement utilisés par PHARM’OS | Non effectué |

## 8. Garde-fous et état PHARM’OS

- Aucun assujettissement légal de l'éditeur, des pharmacies ou d'un prestataire n'est déclaré sans analyse complémentaire.
- Aucun hébergeur n'est déclaré labellisé N-Cloud/G-Cloud ou agréé pour les données de santé.
- Aucun choix d'architecture SaaS/On-Prem n'est arrêté.
- Aucun audit, test, build, prototype, correctif, changement de système, migration, déploiement, service ou opération DEMO n'a été exécuté.
- Aucun courrier, contact ou demande officielle n'a été envoyé.
- Aucun statut D, R, VEF, ARB, A-PRO, GO P0 ou GO STOCK n'est modifié.

**Conclusion :** le décret-loi n°2023-17 ajoute une voie de vérification cyber distincte de l'autorisation et de l'hébergement santé INPDP. La priorité est de qualifier juridiquement l'éditeur SaaS et les fournisseurs d'hébergement, d'obtenir les listes officielles et de clarifier l'articulation des audits.

## 9. Liste officielle ANCS des fournisseurs cloud labellisés — version 6.1

Une liste publique a été retrouvée sur le site officiel de l'ANCS :
https://www.ancs.tn/sites/default/files/2026-10/liste-label-cloud-ANCS-fr-071026.pdf

Le PDF porte **version 6.1, date 17/09/2026** (historique de versions inclus dans le document). C'est la dernière version publique retrouvée lors du contrôle du 30/11/2026 ; aucune version postérieure n'a été identifiée dans les sources consultées.

### Fournisseurs et périmètres affichés

| Fournisseur | Label | Services mentionnés | Date / durée indiquées | Observation au document |
|---|---|---|---|---|
| Tunisie Télécom | N-Cloud | IaaS, espace de colocation | Délivré le 18/07/2025, 1 an ; délai de renouvellement 17/04/2026 | En attente de complétude des exigences de l'article 12 pour renouvellement |
| Dataxion | N-Cloud | Espace de colocation | Délivré le 12/07/2025, 1 an ; délai de renouvellement 11/04/2026 | En attente de complétude des exigences de l'article 12 pour renouvellement |
| Réseaux Formation et Conseils (RFC) | N-Cloud | IaaS, PaaS | Délivré le 12/07/2025, 1 an ; délai de renouvellement 11/04/2026 | En attente de complétude des exigences de l'article 12 pour renouvellement |
| Next Step IT | N-Cloud | IaaS, PaaS, SaaS, colocation | Délivré le 04/04/2026, 1 an ; échéance indiquée 03/01/2027 | Offres SaaS nommées : Zimbra, Veeam, Nakivo et Zabbix |
| NEOledge | N-Cloud | SaaS | Délivré le 11/09/2026, 1 an ; échéance indiquée 10/06/2027 | ELISE en mode SaaS (GED, GEC, BPM, parapheur électronique, capture) |
| Focus Technology Solutions | N-Cloud | IaaS | Délivré le 12/04/2026, 1 an ; échéance indiquée 11/04/2027 | Ligne de la page 4 du même document |

**Prudence sur le statut :** les lignes Tunisie Télécom, Dataxion et RFC comportent explicitement une réserve de renouvellement et des échéances de dépôt déjà passées à la date du document. Il ne faut donc pas les présenter comme labels renouvelés ou valides sans confirmation actualisée. Pour Next Step IT, NEOledge et Focus Technology Solutions, les dates de validité indiquées dans le document doivent être revérifiées à la date d'une éventuelle sélection ; la liste est datée du 17/09/2026 et n'est pas une confirmation en temps réel au 30/11/2026.

Le document précise également que l'usage et la mention du label doivent rester limités au périmètre effectivement labellisé et à sa période de validité. À compter du 1er janvier 2027, les dossiers d'octroi ou de renouvellement doivent inclure un PCA et un PRA élaborés, validés et à jour, ainsi que les justificatifs d'engagement dans une certification ISO 22301 ou le certificat correspondant, le cas échéant.

### Limite essentielle pour PHARM’OS

Cette liste établit l'existence d'un dispositif public N-Cloud et identifie des offres labellisées par périmètre. Elle ne constitue **pas** une liste d'hébergeurs de données de santé agréés au titre de l'article 16 de la décision INPDP n°4/2018. Aucun des fournisseurs listés n'est déclaré agréé pour les données de santé sur cette seule base.

Pour toute sélection ultérieure, il faudra vérifier séparément :
- le label cloud encore valide à la date du choix et couvrant exactement les services utilisés (IaaS, PaaS, SaaS, colocation) ;
- les lieux physiques et accès d'exploitation ;
- l'agrément/qualification spécifique santé prévu par la décision INPDP n°4/2018 ;
- la décision conjointe INPDP/ANCS/INEAS, le contrat d'hébergement approuvé et les obligations propres à chaque responsable de traitement.

**État :** recherche et lecture documentaires seulement ; aucun fournisseur contacté, évalué techniquement, sélectionné ou qualifié pour PHARM’OS.


## 10. Vérification du cadre ANCS d'audit réglementaire et articulation avec l'audit santé INPDP — 30/11/2026

### 10.1 Page institutionnelle ANCS actualisée

La page officielle ANCS « Cadre réglementaire de l'audit » (https://www.ancs.tn/index.php/fr/audit-reglementaire) récapitule les catégories de l'article 6 du décret-loi n°2023-17 : organismes publics, opérateurs/fournisseurs télécom, entreprises dont les réseaux sont interconnectés via les réseaux de télécommunications, fournisseurs d'hébergement/cloud, entreprises traitant automatiquement les données personnelles de leurs usagers dans le cadre de services fournis via les réseaux de télécommunications, et infrastructures numériques d'importance vitale. Elle précise que les audits réglementaires doivent être réalisés par des experts certifiés/autorisés par l'ANCS.

La même page indique que l'ANCS peut assister les organismes soumis à l'audit obligatoire dans la préparation du cahier des charges et communiquer les termes de référence sur demande à audit@ancs.tn. Cette possibilité est une procédure d'assistance disponible ; aucune demande n'a été envoyée dans le cadre de la présente mission.

### 10.2 Textes d'application contrôlés

- Arrêté du 12 septembre 2023 fixant les critères techniques d'audit et les modalités de suivi : PDF institutionnel ANCS https://www.ancs.tn/sites/default/files/refancs/arretes-ancs/Arr%C3%AAt%C3%A92023_audit_fr.pdf ; publication JORT n°105 du 14/09/2023, p.2249. L'article premier impose une mission d'évaluation sur site selon le référentiel ANCS ; les articles 2–4 définissent le rapport, son examen et les motifs de rejet/reprise ; l'article 5 prévoit l'alerte immédiate en cas de risque grave.
- Référentiel d'audit ANCS version 3.0 du 11/09/2023, 101 pages : https://www.ancs.tn/sites/default/files/refancs/Referentiel-Audit.pdf. Il détaille les critères d'évaluation applicables aux organismes soumis à l'obligation d'audit du décret-loi 2023-17 et de ses textes d'application.
- Page officielle ANCS d'audit : https://www.ancs.tn/index.php/fr/audit-reglementaire.

### 10.3 Portée pour PHARM’OS : assujettissement à qualifier, pas à présumer

Les catégories 3 et 4 de l'article 6 sont particulièrement pertinentes à instruire : le fournisseur cloud/hébergement utilisé par PHARM’OS peut relever de la catégorie des fournisseurs d'hébergement ou de cloud ; l'entité qui exploite PHARM’OS SaaS peut relever de la catégorie des entreprises traitant les données personnelles de leurs usagers dans le cadre de services fournis via les réseaux de télécommunications. La catégorie des entreprises dont les réseaux sont interconnectés par télécommunications mérite également une analyse de périmètre, sans en déduire que toute pharmacie ou tout éditeur est automatiquement assujetti.

La qualification doit identifier l'entité juridique concernée, ses réseaux, les services fournis, les traitements effectués, les catégories de l'article 6 pertinentes, et toute classification ou décision administrative applicable. Le simple fait que le logiciel soit accessible par Internet ne suffit pas, dans ce rapport documentaire, à établir définitivement l'assujettissement de chaque acteur.

### 10.4 Articulation avec l'article 14 de la décision INPDP n°4/2018

Deux obligations de nature et de finalité distinctes doivent être suivies séparément :

| Régime | Source | Objet et preuve | Point d'attention |
|---|---|---|---|
| Audit sécurité des traitements de données de santé | Décision INPDP n°4/2018, art.14 | Audit informatique ; copie du rapport à joindre à la demande d'autorisation INPDP ; référentiel de protection santé par décision commune | Le cahier des charges conjoint INPDP/ANCS/INEAS reste non retrouvé ; champ et modalités de l'audit santé doivent être confirmés |
| Audit cyber réglementaire | Décret-loi n°2023-17, art.6–8 ; arrêté du 12/09/2023 | Audit périodique au moins annuel pour les organismes assujettis ; rapport transmis à l'ANCS sous dix jours ; mise en œuvre des recommandations | Assujettissement de l'éditeur, des pharmacies et des fournisseurs à déterminer acteur par acteur |

Aucun texte examiné ne permet de conclure que les deux rapports sont interchangeables. Un audit réalisé par un expert autorisé ANCS selon le référentiel cyber peut fournir des éléments utiles au dossier INPDP, mais ne remplace pas automatiquement le rapport et les exigences du régime santé. Réciproquement, le rapport de sécurité joint à une demande INPDP ne démontre pas à lui seul l'accomplissement d'un audit cyber réglementaire annuel ni la transmission à l'ANCS.

### 10.5 Indépendance et compétence de l'auditeur

La page ANCS rappelle les exigences d'indépendance : l'expert ne doit pas auditer un système auquel il a participé à l'élaboration, la mise en œuvre ou la maintenance au cours des deux années précédant la mission. Elle recommande également de ne pas regrouper dans un même marché l'audit de sécurité et une mission d'élaboration, de mise en œuvre ou de maintenance de composants du système. Ces conditions doivent être intégrées au futur dossier de consultation si PHARM’OS ou son prestataire est confirmé assujetti.

### 10.6 Actions documentaires complémentaires

| Réf. | Action | État |
|---|---|---|
| CYB-07 | Obtenir une position juridique/ANCS sur l'assujettissement de l'éditeur PHARM’OS au titre de l'art.6, catégories pertinentes | Non sollicité |
| CYB-08 | Déterminer séparément l'assujettissement des pharmacies clientes et des fournisseurs cloud/hébergement | Non qualifié |
| CYB-09 | Obtenir la liste à jour des experts et organismes autorisés par l'ANCS | Non obtenue dans ce lot |
| CYB-10 | Obtenir le référentiel complet et les éventuelles mises à jour postérieures à la version 3.0 du 11/09/2023 | Version 3.0 obtenue ; mise à jour ultérieure non établie |
| CYB-11 | Définir un dossier de preuve distinct pour audit cyber ANCS et audit santé INPDP, avec correspondances sans substitution | À instruire |
| CYB-12 | Identifier les réseaux, traitements, entités et sous-traitants réels pour établir le périmètre réglementaire | Non effectué |

### 10.7 Conclusion et limites

Les textes institutionnels consultés rendent le cadre d'audit cyber plus concret : arrêté d'application du 12/09/2023, référentiel ANCS v3.0, rapport type et procédure d'assistance sont publiquement accessibles. Ils ne permettent toujours pas de déclarer PHARM’OS, ses pharmacies clientes ou un fournisseur particulier assujetti sans qualification factuelle et juridique. Ils ne résolvent pas non plus l'absence de preuve du cahier des charges conjoint santé INPDP/ANCS/INEAS.

Aucun audit technique, test d'intrusion, revue de configuration, commande d'expertise, consultation ou demande de termes de référence n'a été effectué. Aucun organisme contacté, aucune classification déclarée, aucune décision PO, aucun statut D/R/VEF/ARB/A-PRO ou GO modifié.


## 11. Listes officielles des experts auditeurs ANCS — contrôle au 30/11/2026

### 11.1 Liste des personnes morales datée du 17/04/2026

Une liste officielle ANCS plus récente que les versions précédemment repérées a été retrouvée et ouverte : « Liste des experts auditeurs autorisés à exercer l’activité d’audit dans le domaine de la cyber sécurité — Personnes morales », datée du 17/04/2026, 7 pages : https://www.ancs.tn/sites/default/files/2026-04/Liste_personnes_morales_certifi%C3%A9es17042026.pdf.

La liste présente notamment les bureaux suivants comme habilités : RESYS-CONSULTANTS (certificat 01), INTELLIGENT SECURITY IT (02), SECURITY SYSTEM CONSULTING (05), SMART SKILLS (06), KEYSTONE GROUP (07), HAT WEB SECURITY (08), CABINET DATN (09), DEFENSYLAB (11), PROTECTED CONSULTING (12), CONSEIL BANCAIRE ET FINANCIER (14) et PWN AND PATCH (15). Il s'agit de la liste de personnes morales publiée par l'ANCS à la date portée sur le document, et non d'une recommandation ni d'une évaluation de leur aptitude à auditer PHARM’OS.

La même liste identifie explicitement des situations particulières de non-conformité ou de régularisation : ATHENA TUNISIE (certificat 03, changement de statut), AMC ERNST & YOUNG (04, en cours de régularisation), SAMA PARTNERS BUSINESS SOLUTIONS (10, en cours de régularisation) et KPMG Entreprises International (13, en cours de régularisation). Ces mentions ne doivent pas être ignorées lors d'une éventuelle consultation ; ces entités ne sont pas présentées dans le document comme ayant une situation ordinaire sans réserve.

### 11.2 Liste des personnes physiques : dernière version publique retrouvée plus ancienne

La page ANCS « Experts auditeurs certifiés » renvoie à des listes distinctes personnes physiques et personnes morales et précise que l'agence publie et met à jour les listes. La liste PDF personnes physiques retrouvée porte la date du 11/09/2023 (2 pages) et identifie trois experts : Saifeddine KHELIFI (certificat 01), Ahmed HARIZE (02) et Bassem LAMOUCHI (03) : https://www.ancs.tn/sites/default/files/2025-10/Listepersonnesphysiquescertifi%C3%A9es11092023new.pdf.

Bien que le fichier ait été placé dans un répertoire web 2025-10, sa date interne est explicitement 11/09/2023. Le chemin de publication ne doit donc pas être confondu avec la date de mise à jour. Aucun PDF personnes physiques daté 2024, 2025 ou 2026 n'a été retrouvé dans la recherche ciblée de ce lot. **Il n'est donc pas possible d'affirmer que cette liste constitue la situation nominative actuelle au 30/11/2026.** La liste personnes morales 17/04/2026 est plus récente, mais ne permet pas de déduire le statut individuel de chaque expert ni sa disponibilité actuelle.

### 11.3 Référentiel et code d'éthique : contrôles de sélection à intégrer

Le code d'éthique ANCS pour les experts personnes physiques, daté du 19/06/2025, a été ouvert : https://www.ancs.tn/sites/default/files/2025-06/Code-ethique-PP-v2025.pdf. Il confirme notamment : confidentialité des informations d'audit ; indépendance et impartialité ; interdiction d'auditer un système auquel l'expert a participé à l'élaboration, la mise en œuvre ou la maintenance durant les deux années précédentes ; maîtrise de l'environnement et des technologies ; responsabilité de l'auditeur ; accord formel préalable de l'audité avant tout outil d'audit basé sur le cloud ; validation préalable du périmètre et de la méthode d'échantillonnage ; plan d'audit détaillé, notamment pour les tests intrusifs.

Ces dispositions doivent être vérifiées également dans le code applicable aux personnes morales et dans les versions en vigueur au jour d'une éventuelle mission. Elles renforcent la nécessité de contrôler l'indépendance vis-à-vis de l'éditeur et des prestataires ayant développé, exploité ou maintenu PHARM’OS.

### 11.4 Référentiel technique ANCS : version la plus récente non établie

La page ANCS d'audit réglementaire continue de mettre à disposition un référentiel d'audit, mais le lien public ne porte pas de date/version explicitement affichée sur la page consultée. Le fichier précédemment récupéré était identifié version 3.0 du 11/09/2023. La recherche ciblée n'a pas permis d'établir l'existence ou l'inexistence d'une version ultérieure. Il faut donc conserver le statut « version 3.0 récupérée ; version courante à confirmer auprès de l'ANCS », plutôt que déclarer définitivement v3.0 comme dernière version.

### 11.5 Contrôle préalable à toute sélection d'auditeur

Avant toute consultation ou contractualisation, le dossier devra demander :
1. certificat ANCS et vérification de validité directement dans la liste officielle la plus récente ;
2. confirmation écrite de la situation actuelle de la personne morale et de chaque expert affecté ;
3. équipe nominative, rôle et CV à jour ;
4. déclaration d'indépendance couvrant les deux années antérieures et les liens avec PHARM’OS, APEX, les pharmacies et fournisseurs ;
5. expérience démontrée sur architecture SaaS/On-Prem, cloud, bases multi-tenant, données de santé, sauvegardes, sécurité applicative et infrastructure ;
6. méthode, périmètre, échantillonnage, outils, tests intrusifs et plan d'intervention soumis à approbation ;
7. règles de confidentialité, stockage et destruction des preuves ; tout outil d'audit cloud soumis à accord formel préalable ;
8. assurance/responsabilité, livrables, traitement des constats critiques et suivi des recommandations ;
9. confirmation distincte de la capacité à contribuer au dossier INPDP, sans présumer que l'habilitation ANCS suffit pour l'article 14 de la décision n°4/2018.

### 11.6 Conclusion

Une liste officielle des personnes morales autorisées, datée du 17/04/2026, est maintenant identifiée. En revanche, la liste des personnes physiques retrouvée porte toujours la date interne du 11/09/2023 et sa mise à jour au 30/11/2026 n'est pas établie. La version actuelle du référentiel technique ANCS reste également à confirmer. Les listes ANCS autorisent l'activité d'audit cyber dans leur périmètre ; elles ne certifient pas automatiquement la compétence santé INPDP, l'indépendance d'un auditeur pour PHARM’OS, ni la réalisation d'un audit INPDP recevable.

Aucun auditeur n'a été sélectionné, contacté ou mandaté ; aucun devis demandé ; aucune donnée PHARM’OS communiquée ; aucun audit ou test technique réalisé. Aucune dépense ni engagement contractuel.

## 12. Code d'éthique des personnes morales et préparation contractuelle (30/11/2026)

Le code d'éthique ANCS applicable aux experts auditeurs personnes morales a été retrouvé et lu directement : version datée du 19/06/2025, six pages : https://www.ancs.tn/sites/default/files/2025-08/Code-ethique-PM-v2025.pdf. Il confirme expressément pour le cabinet : confidentialité des preuves, constats et rapports au minimum « Diffusion Restreinte » ; impartialité et indépendance ; absence d'intervention sur un système auquel le cabinet a contribué à l'élaboration, la mise en œuvre ou l'entretien dans les deux années précédentes ; compétence sur l'environnement et les technologies ; responsabilité des dommages causés pendant l'audit ; accord formel préalable de l'audité avant tout outil d'audit cloud ; équipe présentée à l'ouverture, changement d'équipe approuvé ; périmètre et échantillonnage approuvés ; plan détaillé et PV des interventions sur site.

La recherche du code personnes morales corrige le constat du §11 : l'analyse précédente s'appuyait principalement sur le code personnes physiques. Les exigences correspondantes du cabinet sont désormais vérifiées dans son propre code daté de 2025.

La page officielle ANCS « Cadre réglementaire de l'audit » (https://www.ancs.tn/audit-reglementaire) présente les listes personnes physiques et morales comme listes actualisées et rappelle l'habilitation obligatoire des auditeurs certifiés. La liste personnes morales datée du 17/04/2026 demeure le dernier PDF daté retrouvé dans le contrôle ciblé ; le PDF personnes physiques précédemment récupéré porte une date interne du 11/09/2023. Cette différence de fraîcheur documentaire demeure à résoudre à la date d'une éventuelle consultation. Le référentiel technique récupéré est v3.0 du 11/09/2023 ; la page actuelle propose un téléchargement mais n'affiche pas de numéro/date de version dans le lien visible. Il faut donc demander confirmation de la version courante, sans conclure qu'aucune version ultérieure n'existe.

Un document séparé a été ajouté : 03_RAPPORTS_AUDIT/CADRE_CONTRACTUEL_ET_CAHIER_CHARGES_FUTUR_AUDIT_SECURITE_PHARMOS_20261130.md. Il distingue le contrat de sous-traitance des données, le contrat d'hébergement santé soumis à l'article 16 de la décision INPDP n°4/2018, le marché d'audit cyber ANCS et l'audit sécurité santé INPDP article 14. Il prépare les clauses, les pièces de vérification, le périmètre et les actions, sans être un modèle officiel ni un contrat approuvé.

Aucune sélection de cabinet, demande de prix, consultation, contact, contrat, transfert de données, audit ou test n'a été effectué. Aucun statut métier ou GO n'a été modifié.
