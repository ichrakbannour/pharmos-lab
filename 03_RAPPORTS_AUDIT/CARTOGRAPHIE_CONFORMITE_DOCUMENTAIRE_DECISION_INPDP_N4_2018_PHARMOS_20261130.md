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
| 1 | Objet : préciser l'application de la loi organique 2004-63 aux traitements de données personnelles de santé par les acteurs publics/privés et personnes physiques du secteur sanitaire | Cartographie PHARM’OS des traitements patients, ordonnances, délivrances et données associées | Rattacher chaque traitement à une finalité et à une entité responsable ; pas d'analyse juridique formelle par flux | Couverture partielle |
| 2 | Champ d'application : vise expressément les pharmaciens et pharmacies ; exclusion limitée aux usages exclusivement personnels/familiaux sans communication à des tiers | M07/M17 et cartographie des données patients, ordonnances et délivrances | Identifier le responsable de traitement pour chaque pharmacie, le rôle de l'éditeur et les traitements propres à chaque partie | Couverture partielle |
| 3 | Définitions : données santé, responsable, sous-traitant, tiers, hébergeur (stocke sans traiter), anonymisation, pseudonymisation, communication (donner accès ou stockage) et transfert (communication hors Tunisie) | La cartographie distingue données, pseudonymisation/agrégats, stockage R2 et intervenants envisagés | Qualifier juridiquement chaque entité et chaque accès ; les agrégats HMAC/pseudonymisés ne sont pas automatiquement anonymes ; qualifier les accès distants | Écart documentaire majeur |
| 4–5 | Droit à la protection des données de santé et caractère sensible exigeant le niveau de protection le plus élevé | EXT03 propose cloisonnement, chiffrement, journalisation et contrôle d'accès | Preuves d'exécution et de contrôle absentes ; aucune conclusion de conformité | Couverture de conception seulement |
| 6 | Finalités sanitaires incluant notamment prévention, diagnostic, prescription, traitement, vente de médicaments et gestion de services de santé/couverture | M07, M17, M18 et finalités de dispensation/ordonnance documentées | Registre finalité par finalité, base légale, nécessité, destinataires et exclusion des finalités secondaires non validées | Couverture partielle |
| 7 | Transparence, licéité, finalités déterminées, proportionnalité, exactitude, sécurité dès la conception, respect des droits, étude d'impact et capacité à démontrer les mesures ; exigences étendues aux sous-traitants | EXT03 propose cloisonnement patient, minimisation, chiffrement, journalisation, contrôles d'export et principes de sécurité | Étude d'impact formalisée, preuves de mise en œuvre, responsabilités contractuelles, mesures des sous-traitants et démonstration vérifiable non disponibles | Écart documentaire majeur |
| 8 | Autorisation préalable INPDP pour chaque traitement de données personnelles de santé ; demande présentée par le responsable, son représentant légal ou le sous-traitant, avec justificatifs | Formulaire officiel INPDP santé repéré et examiné ; cartographie des traitements préparée | Aucune demande/récépissé/décision retrouvée ; clarifier si dossiers distincts par pharmacie/responsable, le rôle de l'éditeur et les pièces de chaque partie ; dépôt par le sous-traitant ne transfère pas automatiquement la responsabilité | Écart documentaire bloquant |
| 9 | Traitement sans consentement seulement dans les cas énumérés par la décision et l'article 62 de la loi 2004-63, avec autorisation INPDP ; sinon consentement libre, exprès, éclairé et traçable ; interdiction des finalités publicitaires, marketing et politiques | Option B et restrictions IA/marketing du corpus limitent certaines réutilisations ; consentements et autorisations non documentés | Cartographier finalités et fondements, consentements/ exceptions et autorisations par traitement ; aucune utilisation santé marketing/publicitaire à inférer | Écart documentaire majeur |
| 10 | Durée raisonnable déterminée par le responsable selon nature/finalité, information des personnes et notification à l'INPDP ; approbation possible dans le dossier d'autorisation ; limitation à la durée nécessaire sous réserves prévues | EXT03 prévoit des politiques de rétention par catégorie, mais les durées sont « à valider » | Registre des durées motivées, information, notification et preuve de traitement des demandes d'approbation ; règles de sauvegarde et gel à distinguer | Couverture partielle |
| 11–12 | Conservation sans limite seulement si anonymisation définitive empêchant toute réidentification ; pseudonymisation distincte, réversible par clé séparée et mesures techniques/organisationnelles | La cartographie reconnaît que pseudonymisation/HMAC ne vaut pas anonymisation | Définir critères et preuve d'anonymisation irréversible ; séparer les clés, limiter l'accès et les réidentifications pour données pseudonymisées | Couverture partielle |
| 13 | Mesures de sécurité/intégrité ; accès réservé, protection des transmissions, traçabilité a posteriori des identités, données et dates, sauvegardes sécurisées, contrôle des mises à jour/suppressions/communications ; le texte interdit de modifier le système de traitement sans autorisation INPDP | EXT03 propose chiffrement, journaux sensibles, sauvegardes et contrôle des accès | Audit technique, configurations, preuves de sauvegarde/restauration, gestion des clés et journaux réels non examinés ; portée de l'autorisation de modification à clarifier pour maintenance, correctifs, mises à jour et évolutions ; aucune exemption présumée | Écart documentaire majeur / clarification bloquante |
| 14 | Audit de sécurité informatique et rapport à joindre à la demande d'autorisation ; cahier des charges conjoint INPDP/ANCS (successeur légal de l'ANSI)/INEAS, révisé périodiquement ; audit interne traçant les accès et mises à jour | Exigences recensées dans les addenda et le plan de preuves | Aucun audit technique ; cahier des charges conjoint et décision d'adoption non retrouvés ; périmètre de l'audit (pharmacie, instance, version, hébergeur) et version du référentiel à confirmer | Écart documentaire bloquant |
| 15 | Chaque structure responsable du traitement désigne un chargé de protection ; notification à l'INPDP et publication ; registre, demandes d'accès, activités internes, programme d'amélioration, rapport annuel transmis à l'INPDP et publié ; moyens adéquats | Gouvernance PHARM’OS identifie le titulaire et Super Admin pour les fonctions produit, mais pas de désignation démontrée d'un chargé de protection au sens de la décision | Identifier chaque structure responsable (pharmacie/éditeur selon les traitements) et distinguer DPO, titulaire et Super Admin ; désignations, notifications, publications, registres et rapports non prouvés | Écart documentaire majeur |
| 16 | Hébergement des données de santé en Tunisie ; hébergeur qualifié/agréé par décision conjointe ; consentement ; contrat approuvé INPDP ; accès limité ; usage limité à l'hébergement ; restitution sans copie en fin d'activité ; médecin inscrit à l'Ordre chargé de confidentialité et des décisions d'accès | D3 prévoit une base physique distincte par pharmacie ; conception SaaS/On-Prem, R2, stockage objet et sauvegardes sont décrits | Pays/régions des bases, objets, copies, logs, sauvegardes et accès inconnus ; aucun agrément, contrat approuvé, consentement spécifique ou médecin hébergeur prouvé | Écart documentaire bloquant |
| 17–20 | Communication à un tiers encadrée, en principe consentement exprès traçable ; exceptions légales, garanties du destinataire, limitation aux besoins de coordination/continuité des soins et couverture, information et droit d'opposition | Option B exclut les flux tiers payant CNAM/mutuelles en V1 ; EXT04 décrit des pièces et conventions privées à titre de modèle | Cartographier chaque destinataire et pièce réellement remise ; vérifier consentement/exception, autorisation, contrat et garanties ; aucun flux CNAM/mutuelle à activer | Couverture partielle / flux externes non autorisés |
| 22 | Interconnexion/échange de dossiers de santé entre professionnels : précautions de sécurité, information préalable et consentement, droit d'opposition | EXT03 prévoit certains échanges/contextes d'ordonnance ; aucun flux réel vérifié | Inventaire des interconnexions, parties, données, finalités, contrôles et preuves d'information/consentement ; aucun échange tiers présumé activé | Écart documentaire majeur |
| 21 | Transfert hors Tunisie soumis au consentement et à l'autorisation préalable INPDP ; pays destinataire sur liste adéquate et transfert nécessaire à la finalité | Formulaire officiel de transfert repéré ; cartographie identifie les accès support, cloud, sauvegardes et IA comme inconnus | Aucun pays, bénéficiaire, sous-traitant distant, autorisation ou preuve de nécessité documenté ; accès étranger non réputé autorisé | Écart documentaire bloquant |
| 23–24 | Information préalable et compréhensible sur responsable/sous-traitant, finalité/base, durée, destinataires, droits, technologies et recours ; consentement libre, exprès, éclairé et traçable, sous réserve des exceptions encadrées par l'article 9 | Les spécifications identifient certains champs, justificatifs et contrôles d'accès ; formulaire INPDP décrit les éléments attendus | Notices patient complètes, versions, preuves d'information/consentement, retrait et journal de preuve non retrouvés ; ne pas présenter le consentement comme sans exception ni les exceptions comme automatiques | Écart documentaire majeur |
| 25 | Droit d'accès facilité et à tout moment aux informations sur finalités, catégories, destinataires, durée et éventuel profilage ; modalités directe ou via médecin selon le texte | La conception prévoit un espace patient/accès aux informations mais la couverture complète de ces éléments n'est pas prouvée | Définir procédure, identité du demandeur, délais, réponse, copie et éventuelle médiation médicale ; preuves de traitement des demandes absentes | Couverture partielle |
| 26 | Droits de mise à jour, suppression et opposition pour motifs légitimes ; articulation avec motifs prépondérants et anonymisation | EXT03 prévoit des corrections/contre-écritures et règles de conservation, mais pas un parcours complet de droits RGPD-like | Procédure de demandes, vérification, décision motivée, propagation aux sous-traitants et journalisation ; ne pas confondre suppression juridique et effacement physique d'une trace comptable | Écart documentaire majeur |
| 27 | Droit à la portabilité des données de santé vers un autre responsable, sans opposition ; transfert direct si techniquement possible ou support électronique sécurisé | Le corpus décrit exports, mais pas un parcours de portabilité patient validé | Définir format, périmètre, authentification, sécurité, délais et respect des droits des tiers ; aucun parcours validé | Écart documentaire majeur |

## 3. Articles à compléter avant de déclarer la cartographie exhaustive

Les articles 1 à 27 sont désormais couverts dans la matrice ci-dessus à partir du texte arabe de la décision reproduit dans le recueil INPDP. Les articles 28 à 32 relèvent de la section spécifique à la recherche scientifique ; ils ne sont pas présumés applicables aux traitements officinaux ordinaires, mais une utilisation secondaire des données PHARM’OS à des fins de recherche les ferait entrer dans l'analyse. Les articles 33 à 35 portent sur les données recueillies par des dispositifs électroniques connectés et les garanties associées ; ils deviennent pertinents si PHARM’OS collecte ou intègre des données de tels dispositifs. Aucun module de dispositif connecté ni traitement de recherche n'est réputé activé sur la seule base de cette cartographie.

La copie autonome de la décision hébergée par le Ministère de la Justice tunisien (PDF complet, articles 1–35) a été ajoutée aux sources contrôlées. La couverture documentaire des articles 1–35 est donc complète quant au repérage de leur objet et à leur classement de pertinence, mais l'analyse détaillée des articles 28–35 reste conditionnelle à l'identification d'un traitement PHARM’OS de recherche ou de dispositifs connectés. La présente matrice ne constitue ni une transcription exhaustive ni un avis juridique article par article de ces dispositions conditionnelles.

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

1. Pour l'article 8, chaque pharmacie doit-elle déposer son propre dossier d'autorisation pour le traitement effectué via un logiciel commun, et quelles pièces doivent être fournies par l'éditeur sous-traitant ? Quelle articulation avec l'article 24 et les cas d'absence de consentement de l'article 9 ?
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
| N4-M01 | Cartographier les articles 1–27 et classer les articles 28–35 recherche/dispositifs connectés selon pertinence réelle | P0 documentaire | Articles 1–35 repérés ; détail des articles 28–35 conditionnel à l'usage PHARM’OS |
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

- Copie autonome arabe de la décision INPDP n°4/2018, publiée sur le domaine du Ministère de la Justice tunisien : https://mjs.tn/images/pdf/archive/9.pdf
- Recueil institutionnel INPDP, décision n°4/2018, texte arabe, pages imprimées 52–60 : https://www.inpdp.tn/Receuil_INPDP.pdf
- Boîte à outils santé INPDP / Conseil de l'Europe 2021 : https://www.inpdp.tn/bos.pdf
- Formulaire officiel santé : https://www.inpdp.tn/sante.pdf
- Formulaire officiel transfert : https://www.inpdp.tn/transfert.pdf
- Formulaire officiel communication : https://www.inpdp.tn/communication.pdf
- Manuel de procédures INPDP : https://www.inpdp.tn/Manuel_procedures_INPDP.pdf
- Catalogue officiel Ressources INPDP : https://www.inpdp.tn/Ressources.html

**Réserve :** la source institutionnelle du recueil est une compilation INPDP. L'original signé autonome, une éventuelle publication JORT autonome, les décisions ultérieures, le cahier des charges conjoint et les agréments individuels restent à obtenir.


## 11. Complément de lecture intégrale des articles 1–35 — 30/11/2026

La relecture directe du texte arabe sur les pages imprimées 52–60 confirme :
- **Art. 1–2 :** objet et champ ; les pharmaciens et pharmacies sont nommément inclus.
- **Art. 3 :** définitions essentielles. En particulier, l'hébergeur est défini comme celui qui héberge les données sans les traiter ; la communication inclut la possibilité donnée à un tiers d'accéder aux données ou de les stocker ; le transfert est la communication de données hors Tunisie. Ces définitions rendent nécessaire une analyse des accès support, sous-traitants et lieux d'accès, sans conclure automatiquement à chaque cas distant.
- **Art. 4–5 :** droit à la protection et caractère sensible des données de santé.
- **Art. 6–8 :** finalités admissibles, conditions générales, étude d'impact/démonstration et autorisation préalable INPDP.
- **Art. 9 :** exceptions encadrées au consentement dans les cas renvoyant à l'article 62 de la loi 2004-63, avec autorisation INPDP ; hors exceptions, consentement libre, exprès, éclairé et traçable. Les finalités publicitaires, marketing et politiques sont interdites.
- **Art. 10–12 :** durée raisonnable et notification ; conservation sans limite en cas d'anonymisation définitive ; pseudonymisation réversible encadrée.
- **Art. 13–16 :** sécurité, audit informatique, cahier des charges conjoint, chargé de protection et hébergement exclusivement en Tunisie sous les conditions strictes de l'article 16.
- **Art. 17–22 :** communication à des tiers, exceptions, garanties, droit d'opposition et interconnexion des dossiers médicaux avec information et consentement.
- **Art. 23–27 :** information, consentement éclairé, accès, mise à jour/suppression/opposition et portabilité.
- **Art. 28–32 :** régime particulier de recherche scientifique (finalité, information, consentement, anonymisation/pseudonymisation et diffusion).
- **Art. 33–35 :** données recueillies par dispositifs électroniques connectés et garanties spécifiques.

**Point d'attention juridique :** l'article 24 pose le principe du consentement éclairé et de la demande d'autorisation ; l'article 9 prévoit des cas déterminés de traitement sans consentement, sous les conditions et autorisations prévues. Le dossier PHARM’OS doit donc analyser les deux dispositions ensemble et ne pas coder un consentement obligatoire universel sans exception, ni une exemption générale.

**Hébergement et transfert :** l'article 16 interdit l'hébergement des données de santé hors Tunisie ; l'article 21 encadre en outre le transfert à l'étranger avec consentement et autorisation préalable, destination figurant sur la liste de protection adéquate et nécessité du transfert. Le fait qu'un pays figure sur la liste ne vaut pas autorisation de transfert. La qualification d'un accès distant depuis l'étranger doit tenir compte des définitions de l'article 3 et être confirmée par l'INPDP pour le cas concret.

**Source :** recueil institutionnel INPDP, décision n°4 du 05/09/2018, texte arabe, pages imprimées 52–60, sections de la décision repérées aux lignes du PDF correspondant aux articles 1–35 : https://www.inpdp.tn/Receuil_INPDP.pdf.


## 12. Précisions critiques après lecture complète de la copie autonome ministérielle

La lecture directe du texte arabe intégral (https://mjs.tn/images/pdf/archive/9.pdf, articles 1–35) a permis de préciser quatre exigences :

- **Article 8 :** la demande d'autorisation préalable peut être présentée par le responsable du traitement, son représentant légal ou le sous-traitant. Cette faculté ne signifie pas que le sous-traitant devient automatiquement responsable. Le nombre de dossiers et la répartition des pièces entre pharmacies et éditeur restent à confirmer.
- **Article 13 :** outre les sauvegardes sécurisées, la traçabilité des accès et les contrôles d'intégrité, le texte arabe prévoit qu'aucune modification ne soit apportée au système de traitement sans autorisation de l'INPDP. La portée de cette formule pour les correctifs, mises à jour de sécurité, maintenance, évolutions fonctionnelles et versions doit être clarifiée par écrit avant de la transformer en règle opérationnelle générale. Aucune exemption n'est présumée.
- **Article 14 :** le rapport d'audit informatique doit être joint à la demande d'autorisation ; le cahier des charges est adopté par décision conjointe INPDP/ANCS (successeur légal de l'ANSI)/INEAS et les règles doivent être révisées périodiquement. Un audit interne de traçabilité des accès et mises à jour est aussi prévu.
- **Article 15 :** chaque structure responsable du traitement désigne un chargé de protection, notifie sa nomination à l'INPDP et la publie ; les obligations incluent registre, demandes d'accès, programme d'amélioration et rapport annuel. Le rôle ne doit pas être confondu avec le pharmacien titulaire ou le Super Admin APEX.

Ces précisions sont des constats de lecture du texte arabe, non une consultation juridique. Les questions de portée et d'application concrète restent à soumettre à l'INPDP ou à un conseil compétent.


## 13. Mise à jour institutionnelle — remplacement de l'ANSI par l'ANCS

Le décret-loi n°2023-17 du 11 mars 2023 (JORT n°26, pp.534–539) :
- art.27 : l'Agence nationale de la cybersécurité se substitue à l'ANSI et reprend ses biens, droits et obligations ;
- art.29 : le nom « Agence nationale de la sécurité informatique » est remplacé dans les textes par « Agence nationale de la cybersécurité » ;
- art.30 : entrée en vigueur six mois après publication, soit le 11 septembre 2023.

Ainsi, la référence ANSI de l'article 14 de la décision INPDP n°4/2018 doit être lue aujourd'hui comme **ANCS, successeur légal de l'ANSI**, aux côtés de l'INPDP et de l'INEAS, sous réserve d'évolutions ultérieures.

**Attention :** les labels N-Cloud/G-Cloud prévus par le décret-loi 2023-17 (notamment art.8 et 12) relèvent d'un dispositif cloud/cybersécurité. Ils ne remplacent pas automatiquement la qualification/agrément spécifique de l'hébergeur de données de santé prévue à l'article 16 de la décision n°4/2018, ni le cahier des charges conjoint de son article 14, ni l'approbation INPDP du contrat d'hébergement. Aucun fournisseur ne doit être qualifié d'hébergeur de santé agréé sur la seule base d'un label N-Cloud ou G-Cloud.

Source primaire : https://www.ancs.tn/sites/default/files/D%C3%A9cret-loi2023_17-fr.pdf (JORT n°26 du 11/03/2023, articles 27, 29 et 30).
