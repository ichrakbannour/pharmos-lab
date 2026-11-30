# Cartographie de correspondance documentaire — décision INPDP n°4/2018 et PHARM’OS

**Date :** 30/11/2026  
**Périmètre :** comparaison des dispositions identifiées de la décision INPDP n°4 du 05/09/2018 avec les spécifications PHARM’OS accessibles dans le dépôt et les addenda documentaires du 30/11/2026.  
**Nature :** analyse de couverture documentaire, non avis juridique, non audit technique, non preuve d'exécution ou de conformité.

## 1. Règles de lecture

Quatre états sont employés : **couverture documentaire partielle** (spécification présente, réalisation non prouvée) ; **écart documentaire** (pièces nécessaires absentes) ; **à confirmer juridiquement** (portée opérationnelle à confirmer) ; **non évalué dans ce lot** (aucune interprétation avancée).

La décision n°4/2018 vise explicitement les pharmaciens et les pharmacies (art.2). La présente cartographie couvre donc les traitements officinaux décrits par PHARM’OS, sans présumer que l'éditeur et chaque pharmacie ont le même rôle juridique. Le responsable de traitement, les sous-traitants et les obligations propres à chaque entité doivent être identifiés séparément.

## 2. Matrice article par article — dispositions contrôlées

| Article | Exigence identifiée dans la décision | Correspondance PHARM’OS documentée | Écart / preuve manquante | État |
|---|---|---|---|---|
| 2 | Champ incluant expressément pharmaciens et pharmacies ; exclusion étroite des usages exclusivement personnels/familiaux sans communication à des tiers | M07/M17 et cartographie des données patients, ordonnances et délivrances | Identifier le responsable de traitement pour chaque pharmacie, le rôle de l'éditeur et les traitements propres à chaque partie | Couverture partielle |
| 6 | Finalités sanitaires incluant notamment prévention, diagnostic, prescription, traitement, vente de médicaments et gestion de services de santé/couverture | M07, M17, M18 et finalités de dispensation/ordonnance documentées | Registre finalité par finalité, base légale, nécessité, destinataires et exclusion des finalités secondaires non validées | Couverture partielle |
| 7 | Transparence, licéité, finalités déterminées, proportionnalité, exactitude, sécurité dès la conception, respect des droits, étude d'impact et capacité à démontrer les mesures ; exigences étendues aux sous-traitants | EXT03 propose cloisonnement patient, minimisation, chiffrement, journalisation, contrôles d'export et principes de sécurité | Étude d'impact formalisée, preuves de mise en œuvre, responsabilités contractuelles, mesures des sous-traitants et démonstration vérifiable non disponibles | Écart documentaire majeur |
| 8 | Autorisation préalable INPDP pour le traitement des données personnelles relatives à la santé | Formulaire officiel INPDP santé repéré et examiné ; cartographie des traitements préparée | Aucune déclaration générale ni demande d'autorisation PHARM’OS/pharmacie, aucun récépissé ou décision INPDP retrouvé ; déterminer le demandeur et le périmètre exact | Écart documentaire bloquant |
| 10 | Durée raisonnable déterminée par le responsable selon nature/finalité, information des personnes et notification à l'INPDP ; approbation possible dans le dossier d'autorisation ; limitation à la durée nécessaire sous réserves prévues | EXT03 prévoit des politiques de rétention par catégorie, mais les durées sont « à valider » | Registre des durées motivées, information, notification et preuve de traitement des demandes d'approbation ; règles de sauvegarde et gel à distinguer | Couverture partielle |
| 13 | Mesures de sécurité et d'intégrité, sauvegardes sécurisées, traçabilité et contrôle des accès/opérations | EXT03 propose chiffrement, journaux sensibles, sauvegardes et contrôle des accès | Audit technique, configurations, preuves de sauvegarde/restauration, gestion des clés, journaux réels et contrôles d'intégrité non examinés | Couverture de conception seulement |
| 14 | Audit de sécurité informatique et rapport à joindre à la demande ; règles de protection définies par cahier des charges adopté par décision conjointe INPDP/ANSI/Instance nationale d'accréditation en santé | Exigences recensées dans les addenda et le plan de preuves | Aucun audit technique ; cahier des charges conjoint et décision d'adoption non retrouvés dans les sources consultées ; obtenir version officielle et champ d'application | Écart documentaire bloquant |
| 15 | Désignation d'un chargé de protection des données ; information de l'INPDP et publication ; registre, demandes d'accès, programme d'amélioration et rapport annuel | Gouvernance PHARM’OS identifie le titulaire et Super Admin pour les fonctions produit, mais pas de désignation démontrée d'un chargé de protection au sens de la décision | Déterminer les personnes morales responsables, les obligations respectives, les désignations, notifications, publications, registres et rapports applicables | Écart documentaire majeur |
| 16 | Hébergement des données de santé en Tunisie ; hébergeur qualifié/agréé par décision conjointe ; consentement ; contrat approuvé INPDP ; accès limité ; usage limité à l'hébergement ; restitution sans copie en fin d'activité ; médecin inscrit à l'Ordre chargé de confidentialité et des décisions d'accès | D3 prévoit une base physique distincte par pharmacie ; conception SaaS/On-Prem, R2, stockage objet et sauvegardes sont décrits | Pays/régions des bases, objets, copies, logs, sauvegardes et accès inconnus ; aucun agrément, contrat approuvé, consentement spécifique ou médecin hébergeur prouvé | Écart documentaire bloquant |
| 17–20 | Communication à un tiers encadrée, en principe consentement exprès traçable, finalité limitée, garanties, information des personnes, opposition/retrait et limites de nécessité | Option B exclut les flux tiers payant CNAM/mutuelles en V1 ; EXT04 décrit des pièces et conventions privées à titre de modèle | Cartographier chaque destinataire et pièce réellement remise ; vérifier consentement/exception, autorisation, contrat et garanties ; aucun flux CNAM/mutuelle à activer | Couverture partielle / flux externes non autorisés |
| 21 | Transfert hors Tunisie soumis au consentement et à l'autorisation préalable INPDP ; pays destinataire sur liste adéquate et transfert nécessaire à la finalité | Formulaire officiel de transfert repéré ; cartographie identifie les accès support, cloud, sauvegardes et IA comme inconnus | Aucun pays, bénéficiaire, sous-traitant distant, autorisation ou preuve de nécessité documenté ; accès étranger non réputé autorisé | Écart documentaire bloquant |
| 23–24 | Information des personnes sur responsable, finalités, base, durée, destinataires, droits et technologies ; consentement libre, exprès, éclairé et traçable sous réserve des exceptions | Les spécifications identifient certains champs, justificatifs et contrôles d'accès ; formulaire INPDP décrit les éléments attendus | Notices patient complètes, versions, preuves d'information/consentement, retrait et journal de preuve non retrouvés | Écart documentaire majeur |

## 3. Articles à compléter avant de déclarer la cartographie exhaustive

Les articles suivants de la décision n°4/2018 ne sont pas détaillés dans la matrice ci-dessus. Leur contenu doit être extrait et contrôlé séparément sur le texte arabe avant toute conclusion : **1, 3, 4, 5, 9, 11, 12, 22, 25, 26 et 27**.

Les articles 28 et suivants sont identifiés comme dispositions spécifiques à la recherche en santé et aux autres contextes traités par la fin de la décision. Ils ne sont pas présumés applicables aux traitements officinaux ordinaires sans analyse de leur champ propre.

Ce document est une matrice de couverture des dispositions identifiées, pas encore une transcription exhaustive article 1–35. Les articles non évalués ne sont ni considérés conformes ni considérés non conformes.

## 4. Dossier de preuve requis par entité et par environnement

### 4.1 Pharmacie — responsable de traitement à déterminer

- Identité de l'entité responsable et personne habilitée à signer.
- Finalités, catégories, personnes concernées, bases et destinataires.
- Déclaration et autorisation INPDP applicables, formulaires, récépissés et décisions.
- Notice patient et preuves de consentement/information selon les cas.
- Durées motivées, notification INPDP et registre.
- Chargé de protection, information/publication et rapport annuel selon l'obligation applicable.
- Liste des utilisateurs, fonctions, habilitations, accès, délégations et journaux.

### 4.2 Éditeur PHARM’OS et sous-traitants

- Qualification juridique de chaque rôle (sous-traitant, hébergeur, fournisseur de service, responsable distinct).
- Contrats et instructions, confidentialité, mesures de sécurité, audit, sous-traitance ultérieure, restitution et suppression.
- Inventaire des fournisseurs et pays, dont stockage objet, sauvegardes, observabilité, support, OCR et IA.
- Preuve d'agrément d'hébergement et contrat approuvé lorsque l'article 16 s'applique.
- Identité et rôle du médecin exigé par l'article 16, à confirmer selon le référentiel applicable.

### 4.3 SaaS / On-Prem — inventaire de localisation

Pour chaque base, fichier, scan, réplica, sauvegarde, journal, export, cache et outil de reprise : pays/région et entité opératrice ; sous-traitants ultérieurs ; accès humains et techniques, pays d'origine, durée, finalité et journalisation ; chiffrement, détenteurs et pays d'administration des clés ; contrat, agrément, autorisation et preuve de restitution/suppression.

Aucune de ces preuves techniques ne peut être déduite des seules spécifications.

## 5. Formalités INPDP : ne pas confondre les dossiers

Les formulaires officiels examinés sur le domaine INPDP distinguent :
1. autorisation préalable au traitement de données de santé (sante.pdf), annoncée comme devant être jointe à la déclaration générale ;
2. autorisation préalable de transfert à l'étranger (transfert.pdf) ;
3. autorisation relative à la communication de données (communication.pdf).

La présence de ces formulaires ne détermine pas automatiquement la combinaison applicable à chaque flux. L'INPDP doit confirmer le dossier et les pièces exigibles pour une pharmacie utilisant PHARM’OS, notamment pour l'hébergement local, les sous-traitants et l'accès distant.

## 6. Questions précises à soumettre à l'INPDP — préparation uniquement

1. Pour l'article 8, chaque pharmacie doit-elle déposer son propre dossier d'autorisation pour le traitement effectué via un logiciel commun, et quelles pièces doivent être fournies par l'éditeur sous-traitant ?
2. Quelle est la décision conjointe et la version du cahier des charges visé par l'article 14 ? Est-elle en vigueur et accessible ?
3. Quelles autorités délivrent et publient l'agrément d'hébergeur prévu à l'article 16, et quel registre permet de le vérifier ?
4. Le contrat d'hébergement doit-il être approuvé individuellement pour chaque pharmacie, pour chaque hébergeur, ou selon un autre périmètre ?
5. Comment documenter le consentement prévu à l'article 16 lorsque l'hébergement est mutualisé techniquement mais les bases sont isolées par pharmacie ?
6. Quelles responsabilités et modalités s'appliquent au médecin désigné par l'hébergeur au titre de l'article 16 ?
7. L'accès distant depuis l'étranger à une base tunisienne par un salarié support, un administrateur cloud ou un sous-traitant est-il traité comme communication/transfert pour les traitements officinaux ?
8. Quels éléments précis doivent figurer dans l'étude d'impact et l'audit informatique joints à la demande d'autorisation ?
9. Comment articuler les formulaires santé, communication et transfert lorsqu'un prestataire héberge localement, mais que ses sous-traitants ou équipes de support peuvent intervenir depuis l'étranger ?
10. Quelles règles et pièces sont attendues pour la désignation du chargé de protection, le registre et le rapport annuel de l'article 15 ?

Aucune question n'a été envoyée ; aucun contact n'a été pris.

## 7. Actions de suivi

| ID | Action | Priorité | État |
|---|---|---|---|
| N4-M01 | Extraire et contrôler les articles 1–35 sur le texte arabe ; compléter les articles non évalués | P0 documentaire | En cours |
| N4-M02 | Obtenir décision conjointe et cahier des charges article 14 | P0 | Non obtenu |
| N4-M03 | Obtenir liste/registre et décisions individuelles d'agrément des hébergeurs | P0 | Non obtenu |
| N4-M04 | Établir rôles responsables/sous-traitants pour chaque pharmacie et l'éditeur | P0 | Non documenté |
| N4-M05 | Obtenir les preuves de localisation et d'accès par environnement SaaS/On-Prem | P0 | Non documenté ; audit technique hors mandat actuel |
| N4-M06 | Préparer dossier de déclaration et autorisation de traitement santé | P0 | Préparation documentaire seulement |
| N4-M07 | Qualifier chaque communication et transfert, y compris support distant | P0 | À confirmer par INPDP |
| N4-M08 | Établir dossier de rétention et notices patient | P1 | Durées et preuves manquantes |
| N4-M09 | Clarifier chargé de protection et obligations article 15 par entité | P1 | Non attribué |
| N4-M10 | Vérifier audit informatique et pièces exigées article 14 | P0 | Aucun audit effectué |

## 8. Conclusion

Le corpus de conception PHARM’OS couvre plusieurs principes de protection, mais ces couvertures sont principalement des intentions documentaires. Les lacunes les plus critiques sont l'autorisation préalable de traitement santé, l'audit de sécurité requis par l'article 14, le cahier des charges conjoint, l'agrément et le contrat d'hébergement, la localisation réelle, les transferts/accès distants et la gouvernance article 15.

Ce constat ne constitue ni une déclaration de non-conformité ni une validation. Il indique que le dépôt ne contient pas les preuves nécessaires pour conclure.

## 9. Garde-fous

- Aucun statut D1–D86, R1–R55, VEF, ARB ou A-PRO n'est modifié.
- Option B demeure inchangée ; aucun flux CNAM/mutuelle n'est activé.
- Aucun hébergeur, fournisseur, pays ou transfert n'est déclaré agréé/autorisé.
- Aucun formulaire n'est rempli ou envoyé ; aucun contact externe n'est pris.
- Aucun choix d'architecture, audit technique, code, test, build, prototype, migration, déploiement, service ou DEMO n'est effectué.
- Aucune fusion de PR n'est demandée ou exécutée.

## 10. Sources principales

- Recueil institutionnel INPDP, décision n°4/2018, texte arabe, pages imprimées 52–60 : https://www.inpdp.tn/Receuil_INPDP.pdf
- Boîte à outils santé INPDP / Conseil de l'Europe 2021 : https://www.inpdp.tn/bos.pdf
- Formulaire officiel santé : https://www.inpdp.tn/sante.pdf
- Formulaire officiel transfert : https://www.inpdp.tn/transfert.pdf
- Formulaire officiel communication : https://www.inpdp.tn/communication.pdf
- Manuel de procédures INPDP : https://www.inpdp.tn/Manuel_procedures_INPDP.pdf
- Catalogue officiel Ressources INPDP : https://www.inpdp.tn/Ressources.html

**Réserve :** la source institutionnelle du recueil est une compilation INPDP. L'original signé autonome, une éventuelle publication JORT autonome, les décisions ultérieures, le cahier des charges conjoint et les agréments individuels restent à obtenir.
