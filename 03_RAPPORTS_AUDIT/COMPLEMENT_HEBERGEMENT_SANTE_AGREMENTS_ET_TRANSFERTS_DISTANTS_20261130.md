# Complément — hébergement des données de santé, qualification des prestataires et transferts distants

**Date du contrôle :** 30/11/2026  
**Périmètre :** approfondissement des exigences d’hébergement et de transfert de données de santé en Tunisie, à partir du recueil INPDP, du décret n° 2007-3004, du guide INPDP/Conseil de l’Europe 2021 et du portail administratif Idaraty.  
**Nature :** recherche documentaire ; aucune consultation juridique, demande INPDP, vérification d’un hébergeur, ni validation de conformité PHARM’OS.

## 1. Texte de la décision INPDP n° 4/2018 contrôlé dans le recueil institutionnel

Le recueil officiel INPDP daté du 10/10/2021 reproduit la décision n° 4 du 05/09/2018, dans la section « traitement des données à caractère personnel relatives à la santé » (pagination imprimée du recueil : pages 60 à 63 ; PDF : pages correspondant aux articles 60–63).

Les dispositions françaises reproduites indiquent notamment :
- le traitement des données de santé est soumis à autorisation préalable de l’INPDP ;
- l’Instance peut fixer des précautions et procédures de protection ;
- elle fixe par décision une durée maximale de conservation par domaine ; au-delà de la durée de traitement, la conservation n’est possible qu’après anonymisation ;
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
