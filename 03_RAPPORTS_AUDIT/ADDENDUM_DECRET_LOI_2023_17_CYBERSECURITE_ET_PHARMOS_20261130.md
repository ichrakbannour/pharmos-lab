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
