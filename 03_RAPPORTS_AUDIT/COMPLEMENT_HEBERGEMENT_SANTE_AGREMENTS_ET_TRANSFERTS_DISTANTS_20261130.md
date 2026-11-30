# Complément — hébergement des données de santé, qualification des prestataires et transferts distants

**Date du contrôle :** 30/11/2026  
**Périmètre :** approfondissement des exigences d’hébergement et de transfert de données de santé en Tunisie, à partir du recueil INPDP, du décret n° 2007-3004, du guide INPDP/Conseil de l’Europe 2021 et du portail administratif Idaraty.  
**Nature :** recherche documentaire ; aucune consultation juridique, demande INPDP, vérification d’un hébergeur, ni validation de conformité PHARM’OS.

## 1. Texte de la décision INPDP n° 4/2018 contrôlé dans le recueil institutionnel

Le recueil officiel INPDP daté du 10/10/2021 reproduit la décision n° 4 du 05/09/2018, dans la section « traitement des données à caractère personnel relatives à la santé » (pagination imprimée du recueil : pages 52 à 60 ; le PDF contient la décision n°4/2018, distincte du projet de loi reproduit plus loin).

Les dispositions françaises reproduites indiquent notamment :
- le traitement des données de santé est soumis à autorisation préalable de l’INPDP ;
- l’Instance peut fixer des précautions et procédures de protection ;
- l’article 10 de la décision n°4/2018 prévoit une durée raisonnable définie par le responsable selon la nature et la finalité du traitement, l’information des personnes et la notification à l’INPDP, avec possibilité de demander son approbation ; il ne formule pas la règle de durée maximale par domaine qui figure dans le projet de loi reproduit séparément dans le recueil ;
- la communication ou le transfert de données de santé est interdit sauf autorisation préalable de l’INPDP ;
- le traitement est limité aux cas énumérés dans la décision ;
- les personnes habilitées sont les médecins, le personnel paramédical sous leur responsabilité et les personnes soumises au secret professionnel en raison de leur fonction dans le domaine médical ;
- l’hébergement de données de santé hors du territoire tunisien est interdit ;
- l’hébergement en Tunisie doit être effectué chez un hébergeur agréé par les structures concernées, respectant les conditions de sécurité des systèmes et réseaux ;
- l’INPDP fixe par décision le référentiel applicable à l’hébergement.

**Source primaire institutionnelle consultée :** https://www.inpdp.tn/Receuil_INPDP.pdf  
Les formulations arabes et françaises figurent dans le recueil. La recherche n’a pas récupéré séparément un original signé de la décision n° 4/2018, un acte JORT autonome ou une décision ultérieure modifiant le régime. Le recueil constitue une reproduction institutionnelle solide, mais ne permet pas à lui seul d’établir qu’aucun texte ou référentiel postérieur n’existe.

## 2. Conditions détaillées citées par la boîte à outils santé 2021 : portée à circonscrire

La boîte à outils INPDP/Conseil de l’Europe 2021 (https://www.inpdp.tn/bos.pdf), notamment son guide pour la recherche en santé humaine, décrit des précautions supplémentaires pour l’hébergement de dossiers médicaux :
- hébergement sur le territoire national auprès d’hébergeurs qualifiés/agréés ;
- qualification et accréditation par décision conjointe de l’INPDP, de l’Agence nationale de la sécurité informatique et de l’Instance nationale de l’évaluation et de l’accréditation en santé ;
- contrat entre responsable de traitement et hébergeur, soumis à approbation de l’INPDP selon le guide ;
- limitation des accès et de l’usage des données par l’hébergeur à la seule finalité d’hébergement ;
- restitution des données en fin d’activité et absence de conservation d’une copie par l’hébergeur ;
- désignation par l’hébergeur d’un médecin inscrit au tableau de l’Ordre des médecins, chargé de la confidentialité et des décisions d’accès selon le contrat et la législation.

**Réserve de portée essentielle :** ces modalités sont relevées dans le guide « recherche en santé humaine ». Le guide est un document institutionnel de sensibilisation et d’accompagnement, non un texte réglementaire autonome. Avant de les appliquer comme exigences générales à toute activité officinale, il faut obtenir de l’INPDP une confirmation écrite de leur champ d’application et du référentiel en vigueur. La décision n° 4/2018 reproduite dans le recueil établit bien les exigences générales citées à la section 1, mais le guide ne suffit pas à démontrer que chaque détail contractuel et organisationnel qu’il présente s’applique sans distinction à tous les traitements officinaux.

## 3. Référentiel et liste des hébergeurs : lacune probatoire non levée

La recherche publique ciblée n’a pas permis de retrouver :
1. le texte intégral de la décision conjointe annoncée par le guide ;
2. le référentiel technique d’hébergement annoncé par la décision n° 4/2018 ;
3. une liste officielle actuelle des hébergeurs qualifiés/agréés pour les données de santé ;
4. les décisions individuelles de qualification/accréditation d’un prestataire ;
5. un modèle officiel de contrat d’hébergement ni une procédure publique complète d’approbation du contrat.

Ce constat signifie uniquement **« non retrouvé dans les sources publiques consultées »** ; il ne signifie pas que ces documents, décisions ou hébergeurs n’existent pas.

Aucun prestataire tunisien n’est donc qualifié ou agréé dans le présent audit. Aucun fournisseur cloud, centre de données, opérateur télécom, prestataire de sauvegarde ou service managé ne peut être considéré comme admissible sur la seule base de son implantation en Tunisie, d’une certification ISO, d’une certification étrangère ou d’une déclaration commerciale.

## 4. Accès distant depuis l’étranger : qualification comme transfert dans le guide recherche

Le guide INPDP/Conseil de l’Europe 2021 indique expressément que le transfert hors Tunisie peut s’effectuer par communication, copie, déplacement de données **ou accès à distance à une base située en Tunisie**. Le déplacement physique des données n’est donc pas nécessaire selon cette interprétation du guide. Il vise aussi le cas où le destinataire à l’étranger est un sous-traitant ou un autre responsable de traitement.

Cette indication est importante pour les scénarios PHARM’OS suivants :
- support ou infogérance depuis l’étranger ;
- accès administrateur d’un fournisseur cloud ou d’un sous-traitant hors Tunisie ;
- supervision, télémétrie, observabilité ou analyse à distance ;
- accès distant aux sauvegardes, journaux ou environnements de reprise ;
- outils externes recevant des extraits ou des identifiants de patients.

**Limite de portée :** la définition citée est issue du guide consacré à la recherche en santé humaine. Elle constitue un signal d’interprétation institutionnel fort, mais le présent rapport ne prétend pas avoir établi par une décision juridictionnelle ou un avis INPDP que tout accès distant à des données officinales relève automatiquement du même régime. Cette question doit être soumise explicitement à l’INPDP, en décrivant les rôles, pays, catégories de données, accès et finalités.

En parallèle, le décret n° 2007-3004, article 11, impose une autorisation préalable de l’INPDP avant un transfert de données personnelles vers l’étranger. Le formulaire de demande doit notamment préciser la nature des données destinées au transfert et le pays de destination. L’article 12 prévoit que le silence de l’Instance vaut refus implicite pour une demande d’autorisation ; l’Instance peut aussi conditionner l’autorisation à des précautions écrites et à un engagement signé et légalisé.

Source de contrôle du décret (reproduction bilingue avec références JORT n°96 du 30/11/2007, pp.4039–4041) : https://legislation-securite.tn/latest-laws/decret-n-2007-3004-du-27-novembre-2007-fixant-les-conditions-et-les-procedures-de-declaration-et-dautorisation-pour-le-traitement-des-donnees-a-caractere-personnel/

## 5. Formulaires INPDP et procédure : existence repérée, aucun dépôt

Le portail administratif Idaraty répertorie un formulaire intitulé « Demande d’autorisation préalable de transfert de données de santé », attribué à l’INPDP et disponible en arabe :
https://idaraty.tn/fr/forms/demande-d-autorisation-prealable-de-transfert-de-donnees-vers-l-etranger

Le Manuel de procédures de l’INPDP (octobre 2021), publié sur le domaine de l’Instance, décrit les demandes d’autorisation de santé, de transfert à l’étranger et d’autres catégories. Il confirme les voies de réception du dossier (dépôt contre récépissé, recommandé avec accusé de réception ou moyen laissant une trace écrite).

Limites :
- la page Idaraty identifie le formulaire et son organisme, mais le fichier lui-même n’a pas pu être téléchargé et contrôlé dans cette recherche ;
- le formulaire de transfert n’a pas été comparé au formulaire INPDP actuellement distribué directement par l’Instance ;
- aucune demande n’a été remplie, signée, envoyée ou déposée ;
- l’existence d’un formulaire ne vaut ni avis favorable, ni autorisation de traitement, ni autorisation d’hébergement.

Manuel de procédures : https://www.inpdp.tn/Manuel_procedures_INPDP.pdf

## 6. Anti-confusion : ne pas importer le régime français HDS

La recherche a fait remonter le décret français n° 2018-137 du 26 février 2018 relatif à l’hébergement de données de santé. Ce texte concerne la France et son dispositif de certification HDS ; il ne constitue pas un texte tunisien et ne prouve ni l’existence ni l’équivalence d’un régime tunisien de certification.

Les certifications ou agréments étrangers peuvent être des éléments de sécurité utiles, mais ils ne remplacent pas la qualification/autorisation tunisienne qui serait exigée par les textes applicables.

## 7. Conséquences documentaires pour PHARM’OS

Avant toute décision d’architecture ou de commercialisation SaaS, il faut documenter séparément, pour chaque pharmacie et chaque environnement :
- responsable de traitement et sous-traitants, y compris sous-traitants ultérieurs ;
- catégories de données de santé et finalités ;
- localisation de la production, des sauvegardes, des réplicas, des journaux, de la reprise après sinistre et des exports ;
- pays depuis lesquels un accès technique ou fonctionnel est possible ;
- accès des équipes support, administrateurs, hébergeurs et fournisseurs d’outils ;
- contrats, clauses de confidentialité, restitution/destruction, audit et approbations ;
- décisions d’autorisation INPDP propres aux traitements, communications et transferts applicables ;
- durées de conservation applicables par domaine et décisions INPDP correspondantes.

À ce stade, cette cartographie n’est pas établie par le présent audit documentaire. Les spécifications et rapports existants ne démontrent pas la localisation réelle des données, des sauvegardes ou des accès. Aucun audit de code, d’infrastructure ou de configuration n’a été effectué.

## 8. Questions à adresser à l’INPDP — dossier à préparer, non envoyé

1. Quelle est la décision en vigueur fixant le référentiel d’hébergement des données de santé visé par la décision n° 4/2018 ?
2. La décision conjointe INPDP/ANSI/Instance nationale d’évaluation et d’accréditation en santé citée dans la boîte à outils 2021 a-t-elle été adoptée ? Si oui, communiquer sa référence, sa date et son texte.
3. Existe-t-il une liste officielle à jour des hébergeurs qualifiés/agréés et des périmètres exacts couverts ?
4. Le contrat d’hébergement doit-il être approuvé par l’INPDP pour tous les traitements officinaux, ou seulement dans les cas/périmètres définis par les textes et guides ?
5. L’accès distant depuis l’étranger à une base tunisienne de données de santé est-il traité comme un transfert pour les traitements officinaux, en dehors du champ de recherche scientifique ?
6. Quelles formalités distinctes s’appliquent à l’autorisation du traitement de données de santé, à la communication à des tiers, au transfert international et à l’hébergement local ?
7. Quelles durées maximales de conservation par domaine ont été fixées par décision et quelles règles s’appliquent aux dossiers pharmaceutiques et pièces de dispensation ?

## 9. État et garde-fous

- Aucun statut D1–D86, R1–R55, VEF, ARB ou A-PRO n’est modifié.
- Aucun flux CNAM/mutuelle n’est activé ; Option B demeure inchangée.
- Aucun hébergeur ou pays n’est déclaré agréé, autorisé ou conforme.
- Aucun choix d’architecture SaaS/On-Prem n’est arrêté.
- Aucun formulaire n’a été soumis ; aucun contact externe ni courrier n’a été envoyé.
- Aucun code, infrastructure, configuration, test, prototype, build, migration, déploiement, service ou environnement DEMO n’a été touché.
- Les documents français HDS sont exclus du corpus des sources normatives tunisiennes.

**Conclusion :** le corpus établit un régime documentaire exigeant pour les données de santé, mais la preuve du référentiel tunisien d’hébergement, de la décision conjointe, de la liste des prestataires et des autorisations propres à PHARM’OS demeure manquante. Le point reste bloquant pour conclure sur l’admissibilité d’une architecture SaaS, mais ne constitue pas à lui seul une décision de conformité ou de non-conformité.

## 10. Vérification du catalogue officiel INPDP — 30/11/2026

La page institutionnelle « Ressources » de l'INPDP a été consultée : https://www.inpdp.tn/Ressources.html

Elle répertorie notamment :
- le recueil des textes ;
- le recueil des avis INPDP 2009–2021 ;
- le manuel de procédures ;
- les formulaires de déclaration et d'autorisation ;
- la boîte à outils santé ;
- le livre blanc et les rapports d'activité.

Le catalogue public consulté ne présente pas d'entrée distincte intitulée référentiel d'hébergement des données de santé, cahier des charges conjoint de qualification, registre/liste des hébergeurs qualifiés ou décisions individuelles d'agrément. Cette observation renforce le constat « non retrouvé dans les ressources publiques consultées », sans permettre de conclure à l'inexistence des documents ou à l'absence d'hébergeurs agréés.

Le site officiel fournit également les coordonnées de l'INPDP, mais aucune demande n'a été envoyée et aucun contact n'a été pris. La prochaine preuve utile est une copie officielle du cahier des charges conjoint et une confirmation écrite de l'existence et de la procédure d'accès au registre des hébergeurs qualifiés.


## 11. Contrôle direct des formulaires INPDP — 30/11/2026

Contrairement à la vérification initiale limitée au référencement Idaraty et au manuel de procédures, les fichiers PDF eux-mêmes ont pu être ouverts sur le domaine officiel de l'INPDP.

### 11.1 Formulaire de demande d'autorisation préalable au traitement de données de santé

Source officielle : https://www.inpdp.tn/sante.pdf (PDF de 4 pages affichées ; pagination interne du formulaire 1/5 à 5/5, avec pages composites).

Le formulaire porte le titre « Demande d’autorisation préalable au traitement de données de santé ». Il indique expressément qu'il doit être **impérativement joint au formulaire de déclaration du traitement de données personnelles**.

Les champs consultés couvrent notamment :
- identité du déclarant, du demandeur et de la personne qui traite les données ; distinction déclarant / tiers ou sous-traitant ;
- catégories de données identifiantes et données de santé, finalités, anonymisation et durée de conservation ;
- collecte directe ou indirecte, données liées à la santé et autres catégories sensibles ;
- systèmes, serveurs locaux ou distants, applications et réseaux utilisés ;
- destinataires et localisation, échanges de données, mesures de contrôle d'accès ;
- sauvegarde, destruction, protection contre les intrusions et journalisation des accès, consultations, créations, mises à jour et suppressions ;
- chiffrement, contrôle d'intégrité, sécurité du transport et authentification de l'émetteur/destinataire ;
- question spécifique sur le transfert à l'étranger, avec instruction de mentionner le pays et de remplir le formulaire de transfert si la réponse est positive.

**Limite de portée :** le formulaire contient aussi des champs « chercheur / investigateur » et des rubriques de prélèvements ; son adaptation exacte à une activité officinale courante doit être confirmée par l'INPDP. Son existence officielle ne signifie pas que PHARM’OS ou une pharmacie a déposé une demande ni reçu une autorisation.

### 11.2 Formulaire de demande d'autorisation préalable de transfert à l'étranger

Source officielle : https://www.inpdp.tn/transfert.pdf (PDF de 2 pages affichées ; pagination interne annoncée 1/4 à 4/4).

Le formulaire identifie notamment :
- le demandeur, le bénéficiaire et la finalité du transfert ;
- la nature du bénéficiaire : maison mère, filiale, sous-traitant ou partenaire ;
- le pays de destination ;
- les catégories de données transférées, avec une case spécifique « données de santé » ;
- les garanties mises en œuvre ;
- les contrats avec le responsable de traitement et le sous-traitant, ainsi que les règles internes ;
- une déclaration sur l'honneur portant notamment sur la nationalité tunisienne des responsables de traitement et sous-traitants, ainsi que l'absence d'antécédents judiciaires.

Cette déclaration doit être rapprochée du texte de la loi organique, de son article 22, des exceptions et de la portée de l'article 16 pour les traitements RH. Aucune conclusion générale sur l'éligibilité de chaque société, dirigeant, agent ou sous-traitant PHARM’OS n'est tirée ici. La portée de cette attestation doit être demandée à l'INPDP avant tout dépôt.

### 11.3 Formulaire de communication de données

Source officielle : https://www.inpdp.tn/communication.pdf (PDF de 3 pages).

Ce formulaire distinct concerne une demande d'autorisation préalable de traitement/communication de données. Il documente notamment la finalité, le lieu du système, les catégories de données, l'identité de l'installateur, les personnes habilitées, le traitement par le demandeur ou à une autre adresse, le contrôle d'accès, le stockage, la destruction, les mesures de sécurité, l'information et le consentement.

La présence de ce formulaire distinct confirme qu'il faut éviter de fusionner par hypothèse les formalités de traitement santé, de communication à des tiers et de transfert international. L'INPDP doit confirmer les formulaires requis dans le cas concret d'une pharmacie utilisant PHARM’OS.

### 11.4 Ce que les formulaires impliquent pour le dossier de preuve PHARM’OS

Avant toute demande, le dossier doit pouvoir décrire de manière cohérente :
1. le responsable de traitement et chaque sous-traitant/bénéficiaire ;
2. les finalités, catégories de données et personnes concernées ;
3. les lieux de traitement et de stockage, serveurs locaux/distants, réseaux et pays ;
4. les destinataires, accès de support, sous-traitants ultérieurs et éventuels transferts ;
5. les mesures d'accès, sauvegarde, destruction, journalisation, chiffrement et intégrité ;
6. les durées, l'information des personnes et les garanties/contrats ;
7. les références de la déclaration générale et des autorisations préalables applicables.

Cela révèle un écart documentaire concret : la cartographie PHARM’OS actuelle identifie les catégories et certains modules, mais ne dispose pas encore de l'inventaire vérifié des lieux, serveurs, pays, prestataires, accès distants, contrats et mesures réellement déployées. Les champs du formulaire ne constituent pas une preuve que ces éléments existent ou sont conformes.

## 12. Rectifications documentaires et limites de la recherche sur les hébergeurs

### 12.1 Pagination et conservation — correction explicite

La section 1 de ce complément est corrigée : la décision INPDP n°4/2018 occupe les pages imprimées **52 à 60** du recueil INPDP, et non les pages 60 à 63. Les pages 60–63 ne doivent pas être utilisées pour délimiter la décision.

La règle de durée maximale par domaine ne doit pas être attribuée à l'article 10 de la décision n°4/2018. Cet article traite d'une durée raisonnable définie par le responsable selon la nature et la finalité, avec information des personnes et notification à l'INPDP. La formulation de durée maximale par domaine se trouve dans le projet de loi reproduit séparément dans le recueil. Cette distinction est désormais maintenue dans les livrables correctifs.

### 12.2 L'INEAS et les jeux de données d'établissements accrédités

L'organisme désigné dans la documentation institutionnelle est l'**Instance Nationale de l'Évaluation et de l'Accréditation en Santé (INEAS)**. Le catalogue national des données ouvertes répertorie un jeu de données intitulé « Structures et Établissements de santé accrédités-INEAS », produit par l'INEAS et mis à jour le 21 juillet 2026 : https://catalog.data.gov.tn/fr/dataset/32db1d45-5682-42b9-9f65-12f6eabaf6df

Ce jeu porte sur des structures et établissements de santé accrédités. Il ne constitue pas une liste d'hébergeurs de données de santé et ne prouve pas l'agrément d'un fournisseur cloud ou d'un centre de données au titre de la décision n°4/2018. Aucun hébergeur n'a été identifié sur cette base.

### 12.3 Résultat de recherche actualisé

Les sources institutionnelles consultées confirment l'existence des formulaires de santé, de transfert et de communication, mais ne livrent toujours pas :
- le cahier des charges conjoint/référentiel d'hébergement annoncé ;
- la décision conjointe INPDP/ANSI/INEAS, si elle a été adoptée ;
- une liste officielle des hébergeurs de données de santé qualifiés/agréés ;
- une décision individuelle d'agrément couvrant un prestataire déterminé ;
- une confirmation écrite de la portée de l'accès distant depuis l'étranger pour les traitements officinaux.

Le résultat reste « pièces non retrouvées dans le corpus public consulté », et non « pièces inexistantes ». Les questions de la section 8 restent ouvertes et sont complétées par les précisions ci-dessus.

## 13. État de la mission

- Sources officielles des formulaires santé, transfert et communication ouvertes et examinées ; aucun formulaire rempli ou transmis.
- Référentiel conjoint, liste d'hébergeurs et agréments individuels non obtenus.
- INEAS : le jeu public d'établissements accrédités est distinct d'un registre d'hébergeurs.
- Portée de l'accès distant depuis l'étranger pour les traitements officinaux non confirmée par écrit.
- Aucun contact, courrier, demande, dépense ou engagement externe.
- Aucun statut D/R/VEF/ARB/A-PRO modifié ; Option B inchangée, aucun flux CNAM/mutuelle activé.
- Aucun choix d'architecture, audit technique, code, test, build, prototype, migration, déploiement, service ou DEMO effectué.


## 14. Recherche complémentaire des référentiels et agréments — 30/11/2026

### 14.1 Référence institutionnelle INPDP sur les structures et ressources d'hébergement

Le PDF institutionnel INPDP `liens_structures.pdf` a été ouvert et contrôlé : https://www.inpdp.tn/liens_structures.pdf. Il s'agit d'une page de ressources/références destinée au secteur hospitalier, et non d'un registre d'hébergeurs agréés. La page mentionne, dans une note de contexte, que l'hébergement du secteur public de santé tunisien est assuré par le Centre Informatique du Ministère de la Santé (CIMS). Elle renvoie aussi à des contrats types/référentiels d'hébergement et à un exemple français de certification d'hébergeurs de données de santé.

**Portée probante limitée :** cette référence ne prouve ni que CIMS est agréé selon l'article 16 pour tous les usages, ni qu'il accueille des opérateurs privés ou PHARM’OS, ni qu'un fournisseur privé est agréé. Elle ne contient pas la décision conjointe INPDP/ANCS/INEAS, le cahier des charges conjoint, une liste d'hébergeurs privés qualifiés, ni des décisions individuelles d'agrément.

### 14.2 Recherche ciblée ANCS et INEAS après substitution de l'ANSI

Une recherche ciblée sur les domaines institutionnels ANCS et INEAS, avec les termes « hébergement données de santé », « décision commune », « cahier des charges », « hébergeur agréé » et équivalents arabes, n'a pas permis de retrouver le référentiel conjoint santé ni un registre d'hébergeurs de santé. Les ressources ANCS retrouvées concernent notamment le cadre général de l'audit cyber et les labels cloud N-Cloud/G-Cloud ; ces dispositifs restent distincts de la qualification santé de l'article 16.

La substitution légale ANSI → ANCS depuis le 11/09/2023 (décret-loi n°2023-17, art.27 et 29–30) conduit à rechercher le document conjoint auprès de l'ANCS plutôt que de l'ANSI historique. L'INEAS reste le troisième organisme désigné par l'article 14. Aucune preuve publique examinée dans ce lot n'établit qu'une décision conjointe actualisée a été adoptée après cette substitution.

### 14.3 Sources et distinctions

- Référence INPDP « Hôpitaux publics et privés », page 27 : https://www.inpdp.tn/liens_structures.pdf — référence CIMS pour le secteur public et pistes documentaires, sans statut d'agrément santé démontré.
- Recueil INPDP du 10/10/2021 : https://www.inpdp.tn/Receuil_INPDP.pdf — texte arabe de la décision n°4/2018, art.14 et 16.
- Cadre ANCS d'audit réglementaire : https://www.ancs.tn/audit-reglementaire — concerne l'audit de cybersécurité, non le référentiel conjoint santé.
- Liste cloud ANCS version 6.1 du 17/09/2026 : https://www.ancs.tn/sites/default/files/2026-10/liste-label-cloud-ANCS-fr-071026.pdf — labels cloud, non agrément d'hébergement de données de santé.
- Annuaire officiel de la Présidence du Gouvernement pour l'INPDP : https://pm.gov.tn/fr/details-administration/919 — coordonnées institutionnelles disponibles pour une éventuelle saisine ultérieure, sans qu'aucune saisine ne soit faite ici.

### 14.4 Conclusion actualisée

Au 30/11/2026, le cahier des charges conjoint INPDP/ANCS/INEAS, la décision conjointe d'adoption ou de révision, le registre officiel d'hébergeurs de données de santé et les décisions individuelles d'agrément restent **non retrouvés dans les sources publiques institutionnelles consultées**. Cette formulation décrit le résultat de la recherche et ne permet pas de conclure à l'inexistence des pièces ou à l'absence d'hébergeurs agréés.

Les prochaines preuves nécessaires sont : copie officielle du cahier des charges et de ses versions, référence/date/JORT éventuel de la décision conjointe, liste actuelle des hébergeurs qualifiés/agréés santé, décision individuelle couvrant le prestataire envisagé, et confirmation du périmètre d'accès distant/support. Ces éléments devront être obtenus avant toute conclusion sur une architecture SaaS/On-Prem ou un fournisseur PHARM’OS.

Aucun organisme contacté, aucune demande d'accès à l'information envoyée, aucun courrier, aucun formulaire, aucune dépense et aucun engagement externe. Aucun choix d'hébergeur, aucune architecture et aucun flux n'ont été validés.


## 15. Vérification du CIMS et de ses prestations d'hébergement — 30/11/2026

### 15.1 Présentation officielle du CIMS

Le site officiel du Centre Informatique du Ministère de la Santé (CIMS) présente celui-ci comme un établissement public à caractère non administratif relevant du ministère de la Santé, créé en vertu de la loi n°92-19 du 3 février 1992 : https://www.cims.tn/about-us/. Le site décrit des missions d'accompagnement des structures sanitaires publiques, de développement et de déploiement des systèmes d'information hospitaliers.

La page officielle « Réseaux CIMS » décrit le réseau national de santé, l'interconnexion d'environ 280 structures publiques (indicateurs publiés pour 2020), des services d'accès Internet et l'hébergement de sites web de structures sanitaires : https://www.cims.tn/reseaux-cims/. Cela confirme des prestations numériques/hébergement web dans le secteur public, mais **ne démontre pas** que le CIMS est un hébergeur qualifié/agréé de données personnelles de santé au sens de l'article 16 de la décision INPDP n°4/2018, ni que cette offre couvre les pharmacies privées, les éditeurs ou un SaaS tiers.

### 15.2 Marché public 2026 relatif au centre de données

Le portail officiel HAICOP publie l'appel d'offres Tender-101191, « Maintenance du centre de données du CIMS pour 03 ans », publié le 25/03/2026 et mis à jour le 07/08/2026 : https://www.marchespublics.gov.tn/fr/appels-doffres/Tender-101191. Il confirme l'existence d'un centre de données exploité par le CIMS et un marché de maintenance correspondant. La fiche de marché ne constitue ni une certification de sécurité, ni une décision d'agrément santé, ni une approbation INPDP du contrat d'hébergement au titre de l'article 16.

### 15.3 Conclusion sur la piste CIMS

Le CIMS est une piste institutionnelle crédible pour comprendre l'hébergement numérique du secteur public de santé tunisien. Les éléments publics consultés établissent son statut institutionnel, ses services réseau/hébergement web et l'existence d'un centre de données entretenu par marché public. Ils ne suffisent pas à établir les conditions juridiques de l'article 16 pour un traitement officinal PHARM’OS. Restent à obtenir, avant toute conclusion : la décision/qualification santé applicable au CIMS, le périmètre exact des données et clients couverts, le cahier des charges conjoint INPDP/ANCS/INEAS, et le contrat-type ou contrat d'hébergement approuvé par l'INPDP.

Aucune demande au CIMS ou aux autorités n'a été envoyée ; aucun fournisseur n'est retenu ou déclaré conforme.
