# Dossier de sources — accès éditeur, suppression, services nominatifs et On-Prem (R52–R55)

**Date de recherche : 30/11/2026**  
**Périmètre :** accès d'APEX/PHARM'OS aux données d'une officine, journalisation, fin de contrat et destruction, registres de services nominatifs, données de santé, responsabilités d'installation locale et cybersécurité.  
**Nature :** audit documentaire et rapprochement des sources ; aucune formalité INPDP, qualification d'hébergeur, certification, audit de sécurité ou validation juridique n'a été effectuée.

## 1. Conclusions exécutives

**R52, R53, R54 et R55 restent OUVERTS.** Les textes consultés renforcent la séparation entre autorité de l'officine et rôle de l'éditeur, mais ne permettent pas de fermer les questions de formalités, de durée de conservation, de responsabilités contractuelles et d'hébergement.

Quatre constats importants :

1. Le pharmacien titulaire est le responsable de traitement identifié par le guide INPDP destiné aux pharmaciens pour les traitements liés à la gestion de l'officine. L'éditeur qui intervient pour son compte relève en principe de la sous-traitance : accès sur instruction, contrat, confidentialité, sécurité, contrôle et restitution/suppression à la fin.
2. La loi 2004-63 impose des mesures de sécurité permettant de vérifier a posteriori qui a accédé au système, quelles données ont été introduites, quand et par qui. Elle ne fixe pas, dans les articles consultés, une durée universelle de conservation du journal plateforme.
3. La destruction des données personnelles doit respecter les durées légales applicables et l'article 45 de la loi 2004-63. Les dossiers de santé, ordonnanciers, pièces comptables et journaux de services n'ont pas une durée unique.
4. Le régime général de cybersécurité a évolué : le décret-loi 2023-17 a remplacé l'ANSI par l'ANCS et abrogé les dispositions contraires, notamment la loi 2004-5. Les organismes et prestataires relevant de son article 6 sont soumis à des audits périodiques ; le champ exact applicable à APEX/PHARM'OS et à une officine On-Prem doit être confirmé.

## 2. Sources principales

### 2.1 Loi organique n° 2004-63 du 27 juillet 2004

- PDF du ministère de la Justice / JORT n°61 du 30 juillet 2004 : https://www.justice.gov.tn/fileadmin/medias/organisation_juridictionelle/Loi2004_63fr.pdf
- Site INPDP : https://www.inpdp.tn/Texte.html

Articles utiles :
- **Art. 4–6 :** données personnelles et identifiabilité directe ou indirecte ; définitions du responsable du traitement, du sous-traitant, du tiers, de la communication et de l'interconnexion.
- **Art. 7–8 :** déclaration préalable ou autorisation dans les cas prévus par la loi ; contenu des dossiers et destinataires.
- **Art. 10–12 :** finalité licite, déterminée, explicite ; limitation au nécessaire et interdiction des finalités ultérieures incompatibles.
- **Art. 14–15 et 62–64 :** régime particulier des données de santé ; traitements permis dans les cas prévus par l'article 62 ; l'article 63 réserve le traitement des données de santé aux médecins ou aux personnes soumises, en raison de leur fonction, au secret professionnel ; durée limitée à la finalité.
- **Art. 18–19 :** mesures de sécurité contre les accès, modifications, effacements et communications non autorisés ; les mesures doivent permettre de vérifier a posteriori l'identité des personnes ayant accédé au système, les données introduites, le moment et l'auteur ; sauvegardes sécurisées.
- **Art. 20 :** contrat et sélection du sous-traitant ; il agit dans les limites autorisées par le responsable et doit disposer des moyens techniques nécessaires ; responsabilité civile du responsable et du sous-traitant.
- **Art. 21 et 23 :** correction/mise à jour et confidentialité, y compris après la fin du traitement ou la perte de qualité.
- **Art. 32–42 :** droits d'accès, rectification et opposition.
- **Art. 45 :** destruction à l'expiration de la durée déclarée/autorisée ou légale, ou lorsque la finalité est atteinte / les données ne sont plus nécessaires ; procès-verbal par huissier et présence d'un expert désigné par l'INPDP.
- **Art. 47 :** communication à des tiers sous conditions ; le statut exact du destinataire doit être qualifié.
- **Art. 50–52 :** transfert vers l'étranger soumis à un niveau de protection adéquat et à l'autorisation de l'INPDP.

### 2.2 Boîte à outils INPDP — obligations des pharmaciens et données de santé (2021)

- Publication INPDP : https://www.inpdp.tn/bos.pdf
- Section « Protection des données personnelles — obligations légales des pharmaciens », p. 3–4 du fascicule pharmaciens.

Le document indique que :
- le pharmacien est le responsable de traitement des données utilisées pour la délivrance, la traçabilité, les registres, la facturation et les traitements pharmaceutiques ;
- les clients doivent être informés de l'existence du traitement ;
- les données collectées doivent rester dans les finalités prévues ; toute exploitation commerciale des données de santé est exclue ;
- la durée de conservation des données de santé est fixée de manière raisonnable selon leur nature et la finalité ; elle est notifiée aux personnes et à l'INPDP ;
- les destinataires sont limités au personnel de l'officine et aux autres catégories habilitées selon les conditions exposées par le guide ;
- authentification forte du pharmacien et accès individuel du personnel sont recommandés.

Le même recueil contient des recommandations plus détaillées pour les prestataires et les hébergeurs de données de santé : contrat de sous-traitance, accès sur instruction, engagements de confidentialité, sécurité, contrôle des sous-traitants ultérieurs, coopération aux demandes des personnes, restitution/suppression et audits. Pour les dossiers de santé stockés à distance, il indique un hébergeur qualifié et accrédité au titre de l'article 16 de la délibération n°4 du 5 septembre 2018.

**Réserve :** la boîte à outils est une publication de sensibilisation et d'accompagnement de l'INPDP, pas le texte intégral de la délibération n°4. Les passages propres aux médecins ne sont pas automatiquement transposés aux pharmacies. Le périmètre exact de l'accréditation d'hébergement pour l'ERP officinal doit être confirmé auprès de l'INPDP et des autorités compétentes ; aucune qualification d'hébergeur PHARM'OS n'est présumée.

### 2.3 Décret n° 2007-3004 du 27 novembre 2007

Texte : https://legislation-securite.tn/latest-laws/decret-n-2007-3004-du-27-novembre-2007-fixant-les-conditions-et-les-procedures-de-declaration-et-dautorisation-pour-le-traitement-des-donnees-a-caractere-personnel/

Les articles 8 et 11 décrivent le contenu des déclarations et les cas d'autorisation préalable, notamment communication à des tiers sans consentement et transfert à l'étranger. À rapprocher des exceptions et conditions prévues par la loi 2004-63 ; la formalité ne peut pas être décidée par une règle générique unique pour tous les traitements.

### 2.4 Loi 73-55 — ordonnancier des préparations magistrales

Source DPM : https://dpm.tn/images/pdf/texte/loi-73-55-consolide.pdf

L'article 27 impose l'inscription des ordonnances prescrivant les préparations magistrales dans un ordonnancier coté et paraphé, avec les mentions énumérées par le texte, et une conservation pendant dix ans après le 31 décembre de l'année de clôture définitive.

Cette durée de dix ans est propre à l'ordonnancier visé par l'article 27. Elle ne doit pas être généralisée à tous les services, à tous les registres pharmaceutiques ou à tous les journaux PHARM'OS.

### 2.5 Loi 96-112 du 30 décembre 1996 — conservation comptable

JORT : https://jort.tn/view/journal-officiel/fr/1996/105/loi-96-112/

L'article 25 prévoit une conservation d'au moins dix ans pour les états financiers, documents, livres, balances et pièces justificatives afférents à un exercice comptable. La qualification d'un journal de service, d'une trace technique ou d'un fichier d'export comme pièce comptable n'est pas automatique. R46 et R53 doivent être coordonnés sans étendre artificiellement la durée de dix ans à tout le système.

### 2.6 Décret-loi n° 2023-17 du 11 mars 2023 relatif à la cybersécurité

- PDF publié par l'ANCS : https://www.ancs.tn/sites/default/files/D%C3%A9cret-loi2023_17-fr.pdf
- Présentation ANCS : https://www.ancs.tn/audit-reglementaire

Le texte :
- crée l'Agence nationale de la cybersécurité (ANCS), qui se substitue à l'ANSI ;
- **article 6 :** soumet à audit obligatoire périodique les systèmes d'information et réseaux de certaines catégories d'organismes publics et privés, notamment les fournisseurs d'hébergement/cloud, les opérateurs de télécommunications et les entreprises traitant automatiquement les données personnelles de leurs utilisateurs dans le cadre de services fournis à travers les réseaux de télécommunications ;
- **article 7 :** prévoit un audit au moins tous les douze mois pour les organismes visés ;
- **articles 8, 17, 19 et 20 :** rapport, recommandations, réponse aux incidents et obligations des organismes concernés ;
- **article 28 :** abroge les dispositions contraires, notamment celles de la loi 2004-5, à compter de l'entrée en vigueur du décret-loi ;
- **article 30 :** entrée en vigueur six mois après publication au JORT.

**Conséquence :** l'ancien renvoi à la loi 2004-5 ou à l'ANSI ne doit plus être présenté comme le régime courant. L'applicabilité de l'article 6 à l'éditeur PHARM'OS, à l'hébergeur SaaS, à l'accès distant de maintenance et à une officine On-Prem dépend de la qualification de chaque acteur et de son mode d'exploitation ; une confirmation ANCS est requise.

## 3. Analyse par point ouvert

### R52 — Accès de l'éditeur aux comptes, données et journal plateforme

**Établi :**
- Le pharmacien est le responsable du traitement identifié par le guide INPDP destiné aux pharmaciens pour les données de l'officine.
- L'éditeur qui traite les données pour le compte du pharmacien relève en principe du rôle de sous-traitant défini à l'article 6.
- L'article 20 exige un encadrement contractuel et limite le sous-traitant aux instructions du responsable.
- Les articles 18–19 exigent la sécurité et une traçabilité a posteriori des accès, modifications et introductions.
- Le guide INPDP indique, pour la maintenance des dossiers de santé, que le prestataire technique n'est pas censé lire les données et que le chiffrement doit permettre une intervention technique sans accès au contenu en clair.

**Non établi :**
- qualification définitive d'APEX en responsable distinct, sous-traitant ou rôle mixte selon les traitements (gestion de compte, licence, support, journal plateforme, données officinales) ;
- procédure complète de l'ouverture temporaire de session par l'officine et ses conditions d'urgence ;
- durée légale générale de conservation du journal plateforme ;
- formalité INPDP précise applicable à chacun des traitements et aux accès techniques.

**Garde-fous cohérents avec D72 :**
- Super Admin APEX gère les comptes, licences et habilitations ; il ne consulte pas par défaut les dossiers métier de l'officine ;
- accès de support aux données officinales désactivé par défaut ; si une intervention est légalement et contractuellement justifiée, ouverture temporaire explicite par l'officine, périmètre et durée limités, motif, identité de l'intervenant, journalisation tenant + plateforme et fermeture automatique ;
- privilégier un accès technique sans lecture du contenu en clair ; pas d'usage des données de l'officine à des fins propres ou commerciales ;
- journaliser au minimum l'identifiant, la date/heure, l'action, la ressource consultée, le tenant, le motif et l'issue, avec protection contre l'altération.

**Durée du journal :** l'INPDP propose dans un modèle de registre de recherche en santé une journalisation des accès sur six mois « de préférence ». Ce n'est pas une durée légale générale pour le journal plateforme PHARM'OS. Une durée doit être motivée selon les finalités, incidents, obligations de preuve et risques ; R52 reste ouvert.

### R53 — Suppression des données d'une officine

**Établi :**
- l'article 45 de la loi 2004-63 impose la destruction quand la durée légale/autorisé est expirée, quand la finalité est atteinte ou quand les données ne sont plus nécessaires ;
- la suppression ne peut pas devancer les obligations de conservation particulières : ordonnancier des préparations magistrales (10 ans), pièces comptables (au moins 10 ans selon leur qualification), prescriptions et registres réglementés avec durées propres ;
- les données de santé suivent une durée raisonnable fondée sur la nature et la finalité, selon le guide INPDP pour les pharmaciens ;
- le sous-traitant doit restituer ou supprimer les données à la fin de la prestation selon les instructions et le contrat.

**Non établi :**
- matrice complète de conservation pour chaque catégorie de données PHARM'OS ;
- durées des sauvegardes et copies externalisées ;
- traitement des sauvegardes immuables, journaux de sécurité, caches, exports locaux et archives hors ligne ;
- forme et contenu de la preuve de destruction dans le cycle contractuel PHARM'OS.

**Garde-fous :**
- aucun effacement global à la résiliation sans inventaire des obligations de conservation et export préalable ;
- distinguer données actives, archives réglementaires, journaux techniques et sauvegardes ;
- verrouiller l'accès opérationnel après fin de contrat sans supprimer prématurément les données à conserver ;
- définir une politique d'expiration des sauvegardes et une preuve documentée de destruction, y compris des copies, lorsque les obligations légales le permettent ;
- préserver la séparation physique des bases : aucune fusion de données de plusieurs pharmacies lors d'un transfert ou d'une suppression.

### R54 — Registre nominatif des services (type, nom du client, date)

**Établi :**
- la loi 2004-63 distingue données personnelles et données de santé ; une prestation de soins ou son intitulé peut révéler des informations de santé même sans mesure clinique.
- le guide INPDP destiné aux pharmaciens cite les finalités de dispensation, traçabilité, tenue d'ordonnanciers/registres et facturation ; le pharmacien est le responsable de traitement et les clients doivent être informés.
- la durée de conservation des données de santé doit être raisonnable, liée à la nature et à la finalité, et portée à la connaissance des personnes/INPDP.
- pour injections et vaccinations, le dossier R47 a déjà établi un registre spécial et des mentions supplémentaires en vertu de l'arrêté du 15 juillet 2021. Le registre générique D78 ne remplace pas ce registre spécial.

**Non établi :**
- si chacun des services D78 constitue une donnée de santé ou une simple donnée administrative selon son type exact ;
- base légale et formalité applicable à chaque service, notamment hors injections/vaccinations ;
- durée de conservation distincte par type de prestation ;
- rôle autorisé du prestataire technique dans l'accès aux entrées nominatives.

**Garde-fous :**
- ne conserver que le type de service, le nom et la date lorsque la finalité et la base juridique le justifient ;
- aucune mesure clinique, diagnostic, symptôme, commentaire libre ou dossier patient n'est ajouté par défaut ;
- accès réservé au personnel de l'officine habilité ; support APEX sans accès au contenu en clair ;
- ne pas transmettre ces données à l'IA ;
- séparer le registre spécial injections/vaccinations et ses champs obligatoires du journal minimal générique.

### R55 — Responsabilités On-Prem et hébergement local

**Établi :**
- l'officine reste responsable de son traitement de données et de ses obligations professionnelles ; le prestataire qui agit pour son compte a des obligations de sous-traitant.
- le contrat doit répartir précisément installation, sauvegarde, restauration, sécurité physique, correctifs, support, incidents, fin de contrat et suppression/restitution.
- le décret-loi 2023-17 remplace l'ancien cadre 2004-5 et prévoit un audit obligatoire pour les catégories de l'article 6 ; il ne permet pas de déclarer toute pharmacie automatiquement assujettie sans qualification.
- les transferts de données personnelles à l'étranger sont soumis aux articles 51–52 de la loi 2004-63 ; une intervention distante depuis l'étranger ou une sauvegarde externe peut donc soulever une question de transfert même si la base principale est locale.
- la conservation locale ne dispense pas de sécurité, contrôle des accès, chiffrement, sauvegarde, restauration testée, journalisation et confidentialité.

**Non établi :**
- statut de chaque composant On-Prem : propriété, exploitation, maintenance et administration ;
- partage contractuel des pertes liées à panne matérielle, erreur de manipulation, vol, ransomware, défaut de sauvegarde ou correctif non installé ;
- applicabilité du régime d'audit périodique de l'article 6 du décret-loi 2023-17 à chaque acteur du dispositif ;
- conditions d'accréditation d'un hébergeur de données de santé dans le cas précis de l'ERP officinal et du modèle SaaS/On-Prem ;
- formalités en cas d'accès de support à distance et de transferts hors Tunisie.

## 4. Questions externes indispensables

À soumettre conjointement à l'INPDP, l'ANCS, l'Ordre des pharmaciens et au juriste :

1. APEX/PHARM'OS est-il sous-traitant pur pour l'ensemble des traitements de l'officine, ou responsable distinct pour certains traitements de compte, sécurité, licences, facturation ou journaux plateforme ?
2. Le support technique doit-il être techniquement empêché de lire les données de santé, et quel mécanisme d'accès exceptionnel est acceptable ?
3. Quelle durée l'INPDP considère-t-elle appropriée pour les journaux d'accès, journaux de sécurité et journaux d'administration plateforme, hors durées particulières ?
4. Quelle matrice de conservation s'applique à l'ordonnancier, aux registres réglementés, au registre injections/vaccinations, au journal minimal D78, aux factures, aux journaux comptables, aux dossiers patients et aux sauvegardes ?
5. L'article 16 de la délibération n°4 du 5 septembre 2018 sur l'hébergement de données de santé s'applique-t-il à l'ERP d'une pharmacie et à l'hébergement SaaS PHARM'OS ? Quelle qualification/accréditation est exigée, et par quelle décision conjointe ?
6. Les prestations D78 hors injections/vaccinations doivent-elles être traitées comme données de santé au regard de leur intitulé, ou une distinction par type de service est-elle admise ?
7. Quels acteurs PHARM'OS et quelles configurations On-Prem/SaaS relèvent de l'article 6 du décret-loi 2023-17 ? Quelles obligations d'audit, de rapport, de réponse aux incidents et de classification leur sont applicables ?
8. Quelle portée donner à un accès de maintenance distant depuis l'étranger au regard des articles 51–52 de la loi 2004-63 ?

## 5. Tableau de statut

| Point | État après recherche |
|---|---|
| R52 — rôle éditeur / sous-traitant | Partiellement documenté ; qualification traitement par traitement et contrat à établir |
| R52 — accès support | Guide INPDP recommande accès technique sans lecture des données de santé ; procédure PHARM'OS à confirmer |
| R52 — journal plateforme | Traçabilité a posteriori exigée ; durée légale universelle non identifiée |
| R53 — suppression | Art.45 et durées spéciales établis ; matrice complète et sauvegardes ouvertes |
| R54 — données nominatives de service | Cadre données personnelles/santé établi ; base et durée par service ouvertes |
| R55 — On-Prem | Responsabilités contractuelles à formaliser ; aucune responsabilité automatiquement transférée |
| R55 — cybersécurité | Décret-loi 2023-17 en vigueur ; 2004-5 abrogé pour dispositions contraires ; applicabilité acteur par acteur à confirmer |
| R55 — hébergement santé | Guide INPDP décrit l'exigence d'hébergeur qualifié/accrédité pour les dossiers de santé à distance ; application précise à PHARM'OS à confirmer |
| R52–R55 — VEF | VEF-01 à VEF-13 demeurent NON OBTENUES selon le registre historique |

**Verdict : R52, R53, R54 et R55 OUVERTS.** Aucun de ces points n'est fermé par le seul fait que les règles produit D72/D78 ou la séparation D3 existent. Aucune durée universelle n'est inventée, aucune accréditation n'est présumée, aucune conformité On-Prem/SaaS n'est déclarée. Aucun statut R, arbitrage PO, permission, table, schéma, audit technique, installation, migration ou déploiement n'est autorisé par ce dossier.


## 6. Complément critique — article 22 et formulaires INPDP

Le dossier transversal [protection des données R1/R10/R16/R20/R22/R50/R52/R53/R55](DOSSIER_SOURCES_PROTECTION_DONNEES_R1_R10_R16_R20_R22_R52_R53_R55_20261130.md), déjà présent dans ce dépôt, contient des éléments administratifs qui précisent la présente analyse :

### 6.1 Conditions personnelles des responsables, sous-traitants et agents

L'article 22 de la loi 2004-63 vise les personnes physiques, le représentant légal d'une personne morale et leurs agents ; les conditions de nationalité tunisienne, résidence en Tunisie et absence d'antécédents judiciaires s'appliquent également au sous-traitant et à ses agents. Ces conditions ne figurent pas dans la liste des articles écartés par l'article 16 pour certains traitements RH de l'employeur.

**Conséquence R52/R55 :** la qualification d'APEX/PHARM'OS comme sous-traitant ne suffit pas à clore la question. Il faut faire confirmer l'application de l'article 22 à la personne morale, au représentant, aux agents techniques, aux équipes de support et aux sous-traitants ultérieurs, notamment lorsqu'une intervention est effectuée à distance ou depuis l'étranger.

### 6.2 Formalité INPDP spécifique aux données de santé

Le formulaire officiel INPDP « Demande d'autorisation préalable au traitement de données de santé » indique explicitement qu'il doit être joint au formulaire de déclaration du traitement de données personnelles :
https://www.inpdp.tn/sante.pdf

Le formulaire demande notamment de décrire :
- le responsable, le déclarant, le sous-traitant et les personnes qui traitent les données ;
- les catégories de données, les finalités, les durées et les destinataires ;
- les équipements, serveurs locaux ou distants, systèmes et réseaux ;
- le contrôle d'accès, les sauvegardes, la destruction, la protection contre les intrusions et la journalisation ;
- le chiffrement, l'anonymisation, le contrôle d'intégrité et la sécurité du transport.

Le dossier transversal INPDP relève donc une procédure administrative concrète : **déclaration générale + formulaire spécifique d'autorisation santé joint**. Cela précise le constat plus général de ce dossier. Le dépôt effectif, l'acceptation et les pièces requises pour le cas PHARM'OS ne sont pas démontrés ; le formulaire en vigueur et son application aux traitements de dispensation officinale doivent être confirmés directement avec l'INPDP.

### 6.3 Transfert à l'étranger

Le formulaire officiel « Demande d'autorisation préalable de transfert de données vers l'étranger » identifie le destinataire, le pays, la nature du bénéficiaire (maison mère, filiale, sous-traitant ou partenaire), les catégories de données et les garanties :
https://www.inpdp.tn/transfert.pdf

Il confirme qu'un transfert de données personnelles vers l'étranger doit être instruit par une demande distincte. Un hébergement local principal ne suffit donc pas à exclure un transfert si un support, une sauvegarde, un sous-traitant ou un accès distant situé hors Tunisie intervient sur les données personnelles.

Le formulaire mentionne la nationalité tunisienne et l'absence d'antécédents, alors que l'article 22 ajoute la résidence en Tunisie. Cette différence doit être clarifiée auprès de l'INPDP.

**Conséquence R52/R55 :** cartographier chaque accès distant, lieu d'hébergement, sauvegarde et sous-traitant ; ne pas activer de flux international sur la seule base d'un contrat ou d'une localisation primaire en Tunisie.

### 6.4 Réserve sur la procédure et le statut

Le manuel de procédures INPDP d'octobre 2021 précise la voie déclaration/autorisation et reconnaît des imprécisions ou contradictions dans les textes et leur pratique. Les formulaires publics constituent une preuve de procédure administrative publiée, mais ne prouvent pas qu'APEX, PHARM'OS, une pharmacie ou un hébergeur ont déjà obtenu une déclaration, une autorisation ou une accréditation.

**R52, R53, R54 et R55 restent OUVERTS.** Les conditions de l'article 22, les formalités INPDP, la qualification des acteurs, la durée des journaux, les modalités de destruction et l'applicabilité du régime ANCS doivent encore être confirmées.


### 6.5 Rapprochement exact des articles 8, 16 et 22

La reproduction française du JORT hébergée par le ministère de la Justice confirme le lien entre ces dispositions :

- l'article 8 demande, pour un dossier d'autorisation, une déclaration que les conditions de l'article 22 sont réunies ;
- l'article 16 exempte certains traitements RH de l'employeur des articles 7, 8, 27, 28, 31 et 47 ;
- l'article 22, qui n'est pas dans cette liste, pose les conditions de nationalité tunisienne, résidence en Tunisie et absence d'antécédents judiciaires pour la personne physique ou le représentant légal, leurs agents, ainsi que le sous-traitant et ses agents.

Source primaire : [Ministère de la Justice — loi organique 2004-63, JORT n°61 du 30/07/2004](https://www.justice.gov.tn/fileadmin/medias/organisation_juridictionelle/Loi2004_63fr.pdf), articles 8, 16 et 22.

**Portée opérationnelle à confirmer :** cette lecture textuelle rend indispensable l'inventaire des représentants, agents de support/maintenance, administrateurs, opérateurs d'hébergement et sous-traitants ultérieurs qui peuvent traiter des données personnelles. Il faut demander à l'INPDP si les conditions s'appliquent à chaque catégorie et à chaque forme d'accès (consultation humaine, maintenance technique sans lecture en clair, traitement automatisé, intervention depuis l'étranger). Le texte ne doit pas être dilué en simple clause contractuelle ; il ne doit pas non plus être étendu à des personnes sans qualification préalable du traitement. Aucune équipe n'est déclarée conforme ou non conforme dans le présent audit.
