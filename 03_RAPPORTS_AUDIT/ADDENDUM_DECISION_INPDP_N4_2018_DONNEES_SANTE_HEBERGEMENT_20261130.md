# Addendum — décision INPDP n° 4 du 5 septembre 2018 : données de santé et hébergement

**Date du contrôle :** 30/11/2026  
**Périmètre :** repérage de la décision n° 4 de l’INPDP du 5 septembre 2018 relative au traitement des données personnelles concernant la santé, dans le recueil institutionnel publié par l’INPDP.  
**Nature :** contrôle documentaire de source institutionnelle ; aucune consultation juridique, saisine INPDP ni validation de conformité PHARM’OS.

## 1. Source institutionnelle retrouvée

Le site de l’INPDP héberge un recueil multilingue intitulé « Recueil de la protection des données personnelles », daté du 10 octobre 2021. Son sommaire identifie notamment :
- la loi organique n° 2004-63 du 27 juillet 2004 ;
- le décret n° 2007-3004 du 27 novembre 2007 ;
- la décision INPDP n° 3 du 5 septembre 2018 relative aux pays assurant une protection adéquate ;
- la décision INPDP n° 4 du 5 septembre 2018 relative au traitement des données personnelles concernant la santé.

Source institutionnelle : https://www.inpdp.tn/Receuil_INPDP.pdf  
Page institutionnelle de présentation des textes : https://www.inpdp.tn/Texte.html

Le recueil est publié sur le domaine officiel de l’INPDP et contient le texte arabe ainsi qu’une version française. Une seconde copie autonome de la décision complète a ensuite été retrouvée sur le site du Ministère de la Justice tunisien : https://mjs.tn/images/pdf/archive/9.pdf. Cette copie est une source institutionnelle gouvernementale distincte du recueil. Elle reproduit le titre, la date du 5 septembre 2018, les visas, les articles 1 à 35 et les pages numérotées 1 à 13. Le PDF ne présente toutefois pas, dans les éléments textuels consultés, un procès-verbal séparé ou une signature manuscrite vérifiable. Une publication JORT autonome et une confirmation de l'état juridique actuel au 30/11/2026 restent à établir.

## 2. Dispositions de la décision n° 4 repérées

La décision n° 4 est datée du 5 septembre 2018 et son titre vise expressément les données personnelles relatives à la santé. Dans le recueil, la décision occupe les pages imprimées 52 à 60 ; dans la copie autonome du Ministère de la Justice, elle est paginée de 1 à 13. Les principales dispositions sont :

- **Articles 1–2 — objet et champ :** la décision vise les traitements de données personnelles de santé par les acteurs publics/privés du secteur sanitaire ; elle nomme expressément les pharmaciens et les pharmacies. L'exception personnelle/familiale est limitée à l'usage sans communication à des tiers.
- **Articles 3–5 — définitions et protection :** le texte définit notamment responsable, sous-traitant, hébergeur (stockage sans traitement), communication (donner accès ou stocker) et transfert (communication hors Tunisie), ainsi que l'anonymisation et la pseudonymisation. Les données de santé sont sensibles.
- **Articles 6–9 — finalités, conditions, autorisation et consentement :** finalités admissibles incluant prescription, traitement, vente de médicaments et couverture santé ; sécurité dès la conception, proportionnalité, étude d'impact et démonstration ; autorisation préalable INPDP pour chaque traitement santé. L'article 9 encadre les cas où le traitement peut avoir lieu sans consentement, sous autorisation INPDP ; sinon le consentement libre, exprès, éclairé et traçable est requis. Les finalités publicitaires, marketing et politiques sont interdites.
- **Articles 10–12 — conservation et anonymisation :** durée raisonnable définie par le responsable selon nature/finalité, information des personnes et notification à l'INPDP ; conservation sans limite possible si anonymisation définitive ; pseudonymisation distincte et réversible, encadrée.
- **Articles 13–15 — sécurité, audit et gouvernance :** mesures de sécurité et sauvegardes sécurisées, audit informatique et rapport à joindre à la demande d'autorisation, cahier des charges conjoint INPDP/ANCS (successeur légal de l'ANSI)/INEAS, chargé de protection des données désigné, annoncé à l'INPDP et publié, registre, demandes d'accès, programme d'amélioration et rapport annuel.
- **Article 16 — hébergement :** hébergement des données de santé hors Tunisie interdit ; en Tunisie, hébergeur qualifié/agréé par décision conjointe, consentement, contrat approuvé par l'INPDP, accès limité, usage limité à l'hébergement, restitution sans copie en cas de cessation et désignation d'un médecin inscrit à l'Ordre chargé de la confidentialité et des décisions d'accès.
- **Articles 17–22 — communication, transfert et interconnexion :** communication à un tiers soumise en principe au consentement exprès traçable, avec exceptions légales, garanties et limitation de finalité ; droit d'opposition ; transfert à l'étranger soumis en plus à autorisation préalable, destination sur liste adéquate et nécessité du transfert ; interconnexion soumise à des mesures de protection, information et consentement.
- **Articles 23–27 — droits :** information préalable complète, consentement éclairé, accès, mise à jour/suppression/opposition et portabilité.
- **Articles 28–32 :** dispositions particulières à la recherche scientifique. **Articles 33–35 :** données recueillies par dispositifs électroniques connectés et garanties propres.

Ces éléments ont été contrôlés sur le texte arabe dans le recueil INPDP et dans la copie autonome hébergée par le Ministère de la Justice. Ils ne constituent pas un avis juridique sur leur application détaillée à chaque flux PHARM’OS.

## 3. Incidence potentielle majeure pour PHARM’OS

Cette décision soulève un point bloquant à instruire pour toute architecture PHARM’OS traitant des données de santé :

1. **SaaS et localisation :** l’hébergement hors Tunisie des données personnelles relatives à la santé paraît directement concerné par l’interdiction reproduite dans la décision n° 4. La localisation d’un serveur, d’une sauvegarde, d’un réplica, d’un stockage objet, d’un journal ou d’un service sous-traitant doit être documentée ; le seul emplacement du serveur applicatif ne suffit pas.
2. **On-Prem :** un déploiement chez la pharmacie en Tunisie ne démontre pas à lui seul la conformité de l’hébergeur, des sous-traitants, des sauvegardes, des accès de support ou des transferts éventuels.
3. **Sous-traitance et accès :** les accès distants, l’assistance, l’infogérance, la télémétrie, les outils d’analyse et les transferts à des tiers nécessitent une qualification distincte.
4. **Rétention :** l'article 10 ne fixe pas une durée maximale uniforme par domaine ; le responsable détermine une durée raisonnable selon la nature et la finalité, informe les personnes et notifie l'INPDP. L'article 11 autorise la conservation sans limite uniquement en cas d'anonymisation définitive.
5. **Rôles métier :** la condition liée aux médecins, personnels paramédicaux et personnes astreintes au secret professionnel impose une analyse des rôles et des fonctions, sans conclure que tout utilisateur PHARM’OS peut accéder aux données de santé.

**Aucune conclusion n’est tirée selon laquelle PHARM’OS serait conforme ou non conforme.** La portée de la décision, ses éventuelles évolutions, les référentiels d’hébergement ultérieurs et l’articulation avec les textes législatifs et conventionnels doivent être confirmés par un conseil compétent et/ou l’INPDP.

## 4. Articulation avec le décret n° 2007-3004 et la décision n° 3/2018

Le décret n° 2007-3004 encadre les formalités de déclaration et d’autorisation. Son article 11 reproduit dans le PDF institutionnel INPDP vise notamment les transferts vers l’étranger et certains traitements de données de santé. La décision n° 3/2018 relative aux pays offrant une protection adéquate précise, selon le recueil, que l’inscription d’un pays sur la liste ne dispense pas de l’autorisation préalable prévue par l’article 52 de la loi organique n° 2004-63.

La décision n° 4/2018 ajoute un régime spécifique pour les données de santé, notamment en matière d’hébergement. Il ne faut donc pas assimiler :
- pays figurant sur une liste de protection adéquate ;
- autorisation de transfert ;
- autorisation de traitement des données de santé ;
- autorisation/agrément de l’hébergement en Tunisie.

Ces régimes doivent être lus ensemble par un juriste compétent ; aucun transfert ou hébergement n’est réputé autorisé par le présent rapport.

## 5. Actions de preuve à maintenir ouvertes

| Réf. | Action | État |
|---|---|---|
| INPDP-SANTE-01 | Conserver la copie autonome arabe de la décision n° 4/2018 publiée sur le domaine du Ministère de la Justice ; rechercher une publication JORT autonome ou confirmation d'authenticité | Copie institutionnelle autonome obtenue ; JORT et authentification/signature séparées non établis |
| INPDP-SANTE-02 | Vérifier les décisions et référentiels ultérieurs relatifs à l’hébergement des données de santé en Tunisie | À faire |
| INPDP-SANTE-03 | Vérifier les agréments des hébergeurs tunisiens et les autorités compétentes | À faire |
| INPDP-SANTE-04 | Cartographier les emplacements SaaS/On-Prem : production, sauvegardes, réplication, journaux, support et sous-traitants | Non effectué |
| INPDP-SANTE-05 | Qualifier les rôles/fonctions ayant accès aux données de santé et les obligations de secret | Non effectué |
| INPDP-SANTE-06 | Obtenir une position écrite compétente sur les formalités, l’hébergement, les transferts et les durées de conservation | Non sollicité |

## 6. Garde-fous et état PHARM’OS

- Aucun statut R, VEF, ARB, D ou A-PRO n’est modifié par ce rapport.
- Aucun hébergement, transfert, flux CNAM/mutuelle ou accès de données n’est autorisé par ce rapport.
- Aucun choix d’architecture SaaS/On-Prem n’est arrêté.
- Aucun contact, courrier ou demande d’autorisation n’a été envoyé.
- Aucun test, prototype, build, migration, déploiement ou opération DEMO n’a été réalisé.

**Contrôle effectué :** lecture de l’index du recueil INPDP et des dispositions de la décision n° 4/2018 reproduites dans le PDF institutionnel ; pas d’authentification indépendante de la décision ni de validation juridique de son application à PHARM’OS.


## 7. Complément institutionnel — boîte à outils santé INPDP / Conseil de l’Europe (Tunis, 2021)

Une seconde ressource institutionnelle a été retrouvée sur le site de l’INPDP : **« Sensibilisation à la protection des données à caractère personnel dans le secteur de la santé »**, publiée à Tunis en 2021 avec l’appui de l’Union européenne et du Conseil de l’Europe. PDF : https://www.inpdp.tn/bos.pdf

Cette publication n’est pas un texte réglementaire ni une décision d’autorisation ; c’est une boîte à outils de sensibilisation élaborée en collaboration avec l’INPDP. Elle est néanmoins particulièrement pertinente pour PHARM’OS, car elle comporte une section expressément consacrée aux **pharmaciens**.

### 7.1 Correspondance explicite avec l’activité officinale

La section « Pharmaciens » (pagination imprimée autour de la page 15) indique que les pharmacies peuvent traiter des données sensibles dans plusieurs contextes :
- dossier clients interne, notamment pour le suivi du traitement ou les remises ;
- dossier pharmaceutique partagé pour vérifier les interactions médicamenteuses ;
- intervention des assurances santé publiques et privées ;
- vente en ligne de produits pharmaceutiques, y compris ceux délivrés sur prescription.

Le guide souligne le risque lié à l’usage abusif de données sensibles, financières et d’identification. Ces exemples recoupent plusieurs domaines fonctionnels PHARM’OS (dossier patient, dispensation, interactions, tiers payant et canaux numériques), sans démontrer que toutes ces fonctionnalités sont actuellement activées ni qu’elles relèvent d’un même responsable de traitement.

### 7.2 Hébergement, sous-traitance et sécurité

La boîte à outils reproduit des précautions attendues du responsable de traitement et de l’hébergeur, notamment :
- ne pas héberger les données de santé hors du territoire national ;
- recourir en Tunisie à un hébergeur qualifié/agréé selon les mécanismes décrits ;
- organiser l’hébergement par contrat entre responsable de traitement et hébergeur, avec approbation INPDP selon le guide ;
- limiter les accès, l’usage des données par l’hébergeur à la finalité d’hébergement et prévoir la restitution des données en cas de cessation d’activité ;
- signaler les violations de données à l’INPDP et, le cas échéant, aux personnes concernées.

Le guide indique aussi que lorsqu’un pharmacien confie le stockage de dossiers patients à un prestataire sur des serveurs distants, celui-ci doit être qualifié et accrédité pour l’hébergement de données de santé et la relation doit être formalisée par un contrat de sous-traitance.

### 7.3 Valeur et limites probatoires

- **Valeur :** publication institutionnelle de sensibilisation publiée sur le domaine INPDP, élaborée en collaboration avec l’Instance et le Conseil de l’Europe ; très pertinente pour identifier les questions métier à traiter.
- **Limite :** ce guide ne remplace ni la loi organique, ni la décision n° 4/2018, ni un référentiel d’agrément, ni une décision individuelle de l’INPDP. Il ne prouve pas qu’un prestataire déterminé est agréé, qu’un contrat PHARM’OS a été approuvé, ou qu’une formalité propre à une pharmacie a été accomplie.
- **Point de prudence :** les formulations du guide doivent être rapprochées du texte arabe de la décision n° 4/2018 et de toute décision/référentiel postérieur avant d’arrêter une architecture ou une règle de produit.

### 7.4 Conséquences opérationnelles documentaires

Ajouter aux pièces à obtenir et vérifier :
1. le référentiel d’hébergement des données de santé annoncé par la décision n° 4/2018 ;
2. la liste actuelle des hébergeurs qualifiés/agréés et l’autorité compétente pour leur qualification ;
3. le modèle ou les exigences officielles du contrat d’hébergement/sous-traitance et la preuve de l’approbation INPDP lorsqu’elle est requise ;
4. la cartographie réelle des données de santé PHARM’OS, y compris sauvegardes, réplications, journaux, accès de support et outils tiers ;
5. les preuves propres à chaque pharmacie et à chaque configuration SaaS/On-Prem.

Aucun hébergeur, prestataire ou pays n’est déclaré autorisé ou interdit sur la seule base de ce rapport. Aucun choix d’architecture ni aucune modification des statuts PO n’est effectué.


## 8. Fiche métier « Obligations légales des pharmaciens » — source CNIL et diffusion professionnelle locale

Une copie PDF de huit pages intitulée **« Protection des données personnelles — obligations légales des pharmaciens »** a été retrouvée sur le site du Conseil régional de l’Ordre des médecins du Centre :  
https://www.ordremedecins-centre.org.tn/fileadmin/contenu/Communiques_divers/INPDP/INPDP_guide_pharmaciens.pdf

Le PDF indique explicitement comme source un document de la CNIL française (« Protection des données personnelles — obligations légales des pharmaciens », référence CNIL NS52). La copie consultée est hébergée sur le site du Conseil régional de l’Ordre des médecins du Centre et cite, dans ses références tunisiennes, la loi organique n° 2004-63 et la délibération INPDP n° 4 du 5 septembre 2018. Elle doit donc être qualifiée de fiche métier issue d'une source CNIL et diffusée localement avec références tunisiennes, et non de publication originale de l'INPDP. Son adaptation éventuelle au droit tunisien, sa date et son statut de diffusion restent à confirmer auprès de l'INPDP/CNOPT. Elle n'est ni un acte normatif ni une décision d'autorisation.

### 8.1 Périmètre métier décrit

Le document décrit notamment :
- dispensation et délivrance des produits pharmaceutiques ;
- traçabilité des produits et ordonnancier ;
- registres des produits soumis à enregistrement obligatoire ;
- dossier de suivi pharmaco-thérapeutique ;
- feuilles de soins, factures subrogatoires et transmission aux organismes d’assurance maladie ;
- règlements et bordereaux récapitulatifs ;
- statistiques à partir d’informations anonymisées ;
- échanges avec les professionnels de santé, dans les conditions décrites.

Il identifie des catégories de données personnelles pertinentes pour une officine : identité et coordonnées, numéro de sécurité sociale et taux de prise en charge, adhésion mutuelle, médicaments/produits délivrés, posologie, dates et durée de prescription, historique de dispensation, informations biologiques/pathologiques nécessaires à la dispensation, identité du prescripteur et informations limitées nécessaires à l’activité.

Le document exclut du périmètre de la norme toute exploitation à d’autres fins, notamment commerciales. Cela doit être rapproché des finalités effectivement décidées par chaque pharmacie et des décisions PO PHARM’OS ; le présent rapport ne redéfinit pas les finalités produit.

### 8.2 Durée, destinataires et information

La fiche indique que le responsable de traitement fixe une durée raisonnable en fonction de la nature et de la finalité du traitement, informe les personnes concernées, notifie la durée à l’INPDP et peut demander son approbation dans la demande d’autorisation. Elle énumère notamment comme destinataires possibles le personnel officinal, certains professionnels de santé avec l’accord de la personne, les agents habilités des organismes d’assurance maladie, les personnels habilités des mutuelles et certains organismes de recherche/évaluation dans les conditions légales.

Elle demande d’informer les patients de l’identité du responsable, des finalités, du caractère obligatoire/facultatif des informations, des destinataires, des droits et des transmissions envisagées ; les mentions doivent figurer sur les formulaires de collecte.

### 8.3 Sécurité et limites

La fiche mentionne l’authentification forte du pharmacien, le verrouillage automatique, le chiffrement des données sensibles et l’usage d’un mot de passe pour le personnel de la pharmacie.

**Limites :** la fiche cite explicitement la CNIL NS52 comme source ; elle ne suffit pas à démontrer qu'il s'agit d'une adaptation validée officiellement par l'INPDP, ni qu'elle constitue la version actuellement applicable ou que ses modalités correspondent à chaque configuration SaaS/On-Prem. Les destinataires et transmissions qu’elle énumère ne constituent pas une autorisation générale de transfert ou de communication. La durée qu’elle évoque doit être lue avec la décision n° 4/2018, la loi organique et toute décision INPDP postérieure.

### 8.4 Rapprochement PHARM’OS à conduire (sans activation)

Cette pièce fournit une grille métier de rapprochement à effectuer, sans préjuger du résultat :
1. vérifier quelles données de santé sont réellement collectées par PHARM’OS et dans quels modules ;
2. distinguer dispensation, ordonnancier, registres réglementés, suivi pharmaco-thérapeutique, tiers payant et statistiques anonymisées ;
3. associer à chaque finalité ses destinataires et bases juridiques, sans activer les flux mutuelles/CNAM non autorisés par Option B ;
4. examiner l’information patient, les droits et la preuve des consentements lorsqu’ils sont requis ;
5. rapprocher les durées de conservation des règles par domaine et des obligations pharmaceutiques ;
6. vérifier les mesures d’authentification, de verrouillage, de chiffrement, de journalisation et de contrôle des accès ;
7. vérifier que les statistiques sont effectivement anonymisées et qu’aucune réutilisation commerciale non prévue n’est introduite.

Aucun statut D/R/VEF/ARB/A-PRO n’est modifié ; aucune permission, transmission, finalité secondaire ou fonctionnalité n’est créée ou activée.

## 9. Contrôle correctif du texte arabe et de la pagination — 30/11/2026

Une relecture du PDF institutionnel à partir de la table des matières et du texte arabe a permis de préciser la pagination et de distinguer la décision n°4/2018 du projet de loi organique reproduit plus loin dans le même recueil.

### 9.1 Pagination et portée

- La décision INPDP n°4 du 05/09/2018 commence à la page imprimée **52** du recueil INPDP et se termine à la page imprimée **60** ; la décision n°5 commence page imprimée 61.
- Les articles 16 à 21 de la décision n°4 sont reproduits aux pages imprimées **57–58** ; les articles 23 à 27 aux pages 58–59 ; les articles 28 à 35 (recherche et objets connectés) aux pages 59–60.
- La section du recueil intitulée « Projet de loi organique relatif à la protection des données à caractère personnel », annoncée à partir de la page imprimée 109, est un projet de loi. Ses articles 62–63 et autres dispositions ne doivent pas être confondus avec les articles numérotés de la décision n°4.
- Le texte de la décision n°4 est reproduit en arabe dans le recueil institutionnel ; les éléments ci-dessous sont contrôlés à partir de cette version arabe, non d'une traduction française complète de la décision.

### 9.2 Champ d’application explicite aux pharmacies

L'article 2 de la décision n°4 vise les personnes physiques et morales qui traitent des données personnelles de santé, et énumère expressément les **pharmaciens** et les **pharmacies**, aux côtés d'autres acteurs de santé. La décision n'est donc pas limitée à la recherche scientifique. Elle prévoit également une exclusion limitée pour les traitements à finalité exclusivement personnelle ou familiale, sans communication à des tiers.

L'article 6 cite parmi les finalités possibles la prévention, le diagnostic, la prescription, le traitement, la vente de médicaments et la gestion des services médicaux par les membres des professions de santé, ainsi que la couverture sanitaire et sociale, sous réserve des conditions de la décision.

### 9.3 Obligations centrales de la décision n°4 — lecture des articles arabes

- **Article 7 — conditions de traitement :** transparence et licéité, finalités déterminées, proportionnalité, exactitude, sécurité dès la conception, respect des droits, étude de l'impact potentiel sur la protection des données et la vie privée ; le responsable et son sous-traitant doivent pouvoir démontrer les mesures prises. Les responsables/sous-traitants qui ne sont pas membres des professions de santé doivent respecter les règles du secret professionnel et le même niveau de protection.
- **Article 8 — autorisation préalable :** tout traitement de données personnelles relatives à la santé est soumis à une autorisation préalable de l'INPDP, au moyen du formulaire et des justificatifs requis.
- **Article 10 — durée :** le responsable fixe une durée raisonnable en fonction de la nature et de la finalité du traitement, informe les personnes concernées et notifie l'INPDP. Il peut demander l'approbation de cette durée dans le dossier d'autorisation. Le traitement ne doit pas dépasser la durée nécessaire à sa finalité, sous réserve des cas d'intérêt public et d'anonymisation prévus par le texte.
- **Article 13 — sécurité :** mesures de sécurité et d'intégrité, prévention des accès et modifications non autorisés, sauvegardes sécurisées, contrôle des opérations de mise à jour/suppression/communication.
- **Article 14 — audit et cahier des charges :** les systèmes concernés doivent faire l'objet d'un audit de sécurité informatique et le rapport correspondant accompagne la demande d'autorisation. Les règles de protection sont fixées dans un cahier des charges par décision conjointe de l'INPDP, de l'ANSI et de l'Instance nationale d'accréditation dans le domaine de la santé.
- **Article 15 — chargé de protection des données :** le responsable doit désigner un chargé de protection des données, informer l'INPDP et publier sa désignation ; les missions incluent registre des traitements, réception des demandes d'accès, organisation des activités internes, programme d'amélioration et rapport annuel.
- **Article 16 — hébergement :** l'hébergement des données personnelles de santé hors du territoire tunisien est interdit. Sur le territoire tunisien, l'hébergeur doit être qualifié et agréé par décision conjointe INPDP/ANSI/Instance nationale d'accréditation en santé ; le consentement de la personne concernée est requis ; le contrat responsable-hébergeur doit être approuvé par l'INPDP ; l'accès est limité à la personne concernée ou son représentant et au responsable/sous-traitant ; l'hébergeur ne peut utiliser les données qu'à la seule fin d'hébergement ; en cas de cessation, il restitue les données et ne conserve aucune copie ; il désigne un médecin inscrit à l'Ordre des médecins responsable de la confidentialité et des décisions d'accès prévues au contrat.
- **Articles 17–20 — communication :** communication à un tiers soumise en principe au consentement exprès écrit/électronique ; exceptions légales et autorisation INPDP dans les cas prévus ; le destinataire s'engage à ne pas réutiliser les données hors finalité et à fournir des garanties techniques et organisationnelles ; les échanges sont limités à ce qui est nécessaire à la coordination médicale, à la continuité des soins, à la prévention ou au suivi de la couverture médicale/sociale ; information de la personne sur les données communiquées et les destinataires ; droits d'opposition et de retrait selon les conditions du texte.
- **Article 21 — transfert à l'étranger :** en plus du consentement de la personne, transfert de données de santé hors Tunisie soumis à autorisation préalable de l'INPDP ; le pays de destination doit figurer sur la liste des pays offrant une protection adéquate et le transfert doit être nécessaire à la finalité du traitement.
- **Article 23 — information :** information sur l'identité du responsable/sous-traitant, la finalité et la base légale ou contractuelle, la durée de conservation, les destinataires, les droits d'opposition/retrait/accès/mise à jour/suppression, les technologies utilisées et la possibilité de saisir l'INPDP.
- **Article 24 — consentement éclairé :** consentement libre, exprès, éclairé et traçable, sous réserve des exceptions prévues par la décision et la loi.

### 9.4 Conséquences correctives pour les constats antérieurs

1. **Portée officinale confirmée dans la décision elle-même :** l'application de la décision n°4 aux pharmacies et pharmaciens est explicite à l'article 2 ; la réserve de portée « recherche scientifique seulement » ne s'applique qu'aux dispositions spécifiques des articles 28–32 sur la recherche, pas au régime général des articles 1–27.
2. **Hébergement :** l'interdiction hors Tunisie et les exigences d'agrément, de contrat approuvé, de consentement, de limitation des accès, de restitution et de médecin responsable sont bien énoncées dans l'article 16 de la décision n°4, et non seulement dans le guide de recherche ou le projet de loi.
3. **Durée de conservation :** la formulation antérieure de la section 2 qui attribuait à la décision n°4 une durée maximale fixée par l'INPDP pour chaque domaine est incorrecte. Cette formulation provient du projet de loi organique reproduit plus loin dans le recueil, non de l'article 10 de la décision n°4. L'article 10 de la décision n°4 prévoit une durée raisonnable fixée par le responsable selon la nature et la finalité, information des personnes et notification à l'INPDP, possibilité de demander approbation, et limitation à la durée nécessaire sauf exceptions d'intérêt public/anonymisation.
4. **Rôles :** la décision impose un chargé de protection des données à l'article 15. Il faut vérifier son application institutionnelle et les conditions de mise en œuvre actuelles avant d'en faire une conclusion opérationnelle pour chaque pharmacie ou l'éditeur.
5. **Audit de sécurité :** l'article 14 prévoit un audit de sécurité informatique et un rapport à joindre à la demande d'autorisation ; cela renforce le besoin de preuve, mais n'autorise pas cette mission documentaire à réaliser un audit technique.
6. **Accès distant :** la décision définit la communication comme la possibilité donnée à un tiers d'accéder aux données ou de les stocker, et le transfert comme une communication de données hors Tunisie. Un accès distant depuis l'étranger soulève donc directement la question d'une communication/transmission hors territoire. Le guide de recherche santé explicite en outre l'accès distant comme transfert dans son contexte. Pour un support ou sous-traitant opérant depuis l'étranger dans un contexte officinal, la qualification doit être soumise à l'INPDP ; aucun accès distant de ce type n'est présumé autorisé.
7. **Réserve de preuve persistante :** le recueil institutionnel donne le texte arabe de la décision, mais l'original signé autonome, son éventuelle publication JORT autonome et les décisions ultérieures fixant le cahier des charges conjoint et la liste des hébergeurs qualifiés n'ont pas encore été obtenus séparément.

**Sources de lecture :** recueil INPDP, décision n°4/2018, pages imprimées 52–60, articles 1–35 ; en particulier pages 52–58 pour champ, traitement, hébergement, communications et transferts. https://www.inpdp.tn/Receuil_INPDP.pdf

Cette section 9 corrige et prévaut sur toute formulation antérieure du présent addendum qui indiquait une pagination différente, réduisait le champ général à la recherche ou attribuait à la décision n°4 les règles de conservation issues du projet de loi reproduit séparément.


## 10. Copie autonome de la décision — Ministère de la Justice tunisien (30/11/2026)

Une copie autonome complète de la décision n°4 du 5 septembre 2018 a été retrouvée sur le domaine gouvernemental du Ministère de la Justice : https://mjs.tn/images/pdf/archive/9.pdf.

Le document :
- identifie l'INPDP et le titre arabe exact de la décision ;
- porte la date du 5 septembre 2018 ;
- reproduit les visas, dont la loi organique 2004-63, la législation pharmaceutique, la loi de sécurité informatique et le décret 2007-3004 ;
- contient les articles 1 à 35, avec pagination propre 1 à 13 ;
- confirme directement l'inclusion expresse des pharmaciens et pharmacies (art.2), les définitions de l'article 3, l'autorisation préalable de l'article 8, les obligations de sécurité/audit/DPO (art.13–15), l'interdiction d'hébergement hors Tunisie et les conditions d'hébergement local (art.16), les communications/transferts (art.17–22) et les droits des personnes (art.23–27).

**Portée probatoire :** cette découverte corrige l'état de la recherche : la décision n'est plus seulement disponible au sein du recueil INPDP ; une copie autonome est publiée sur un domaine gouvernemental. En revanche, la page consultée ne permet pas de confirmer une signature manuscrite/électronique, un procès-verbal autonome, une publication JORT ni une éventuelle décision ultérieure modifiant le texte. Le statut juridique consolidé doit rester à confirmer.

La copie autonome a aussi permis de contrôler les articles 28–35 : articles 28–32 dédiés à la recherche scientifique ; articles 33–35 aux dispositifs électroniques connectés. Ces derniers ne doivent pas être classés comme « recherche » et ne deviennent directement applicables à PHARM’OS que si des données de dispositifs connectés sont effectivement traitées.

**Source primaire institutionnelle complémentaire :** https://mjs.tn/images/pdf/archive/9.pdf.


## 11. Contrôle approfondi des articles 8, 13, 14 et 15 sur la copie ministérielle — 30/11/2026

L'ouverture complète de la copie autonome du Ministère de la Justice (PDF de 19 pages, décision arabe aux pages PDF 1–18, pagination imprimée 1–13) permet de préciser plusieurs obligations opérationnelles qui doivent être conservées sans extrapolation.

### Article 8 — demande d'autorisation
- Chaque traitement de données personnelles de santé est soumis à autorisation préalable INPDP.
- Le texte indique que la demande peut être présentée par le responsable du traitement, son représentant légal **ou le sous-traitant**, au moyen du formulaire dédié et accompagnée des justificatifs.
- L'INPDP prévoit un guide de procédure établi en coordination avec les services et structures du ministère de la Santé.
- La décision doit être motivée ; le délai d'un mois est interrompu si des précisions ou pièces supplémentaires sont demandées.

**Conséquence PHARM’OS :** ne pas supposer que seul l'éditeur ou seul le pharmacien doit déposer. Identifier le responsable pour chaque traitement et confirmer avec l'INPDP la répartition des dossiers entre chaque pharmacie, l'éditeur et les éventuels sous-traitants. La possibilité pour un sous-traitant de déposer ne transfère pas automatiquement la responsabilité juridique du responsable.

### Article 13 — sécurité, traçabilité et modifications du système
Le texte arabe énumère notamment :
- protection contre l'accès, la copie, la modification, le transfert ou la destruction par des personnes non autorisées ;
- interdiction d'introduire une modification au système de traitement sans obtenir l'autorisation de l'INPDP ;
- contrôle de l'utilisation du système par les seules personnes autorisées ;
- protection des données lors des transmissions et transferts ;
- dispositif permettant de vérifier a posteriori l'identité des personnes ayant accédé au système, les données introduites et la date des opérations ;
- sauvegardes sécurisées ;
- vérification des mises à jour, suppressions et communications et mesures spécifiques de contrôle des données et bases.

**Point bloquant à clarifier avant toute évolution de PHARM’OS :** la formulation relative à toute modification du système de traitement est large. Il faut demander à l'INPDP si elle vise les changements substantiels du traitement (finalités, catégories, destinataires, architecture, sous-traitants, lieux, mesures) ou également les correctifs, mises à jour de sécurité, maintenance, évolutions fonctionnelles et changements de version. Aucun périmètre d'exemption n'est présumé. En attendant une réponse écrite, le rapport ne traduit pas cette clause en interdiction opérationnelle universelle de toute maintenance ; il la marque comme condition préalable de qualification et de gouvernance des changements.

### Article 14 — audit et cahier des charges conjoint
- Le système de traitement doit faire l'objet d'un audit de sécurité informatique dans les cas visés par l'article 13 ; une copie du rapport d'audit est jointe à la demande d'autorisation.
- Les règles de protection sont fixées par un cahier des charges adopté par décision conjointe de l'INPDP, de l'Agence nationale de la sécurité informatique et de l'Instance nationale d'accréditation dans le domaine de la santé.
- Le texte prévoit une révision périodique des règles et un système d'audit interne permettant de tracer tous les accès aux bases et leurs mises à jour, avec identification des personnes ayant réalisé ces opérations.

Le cahier des charges n'a pas été localisé dans les sources publiques institutionnelles consultées. Il demeure nécessaire d'obtenir sa référence, sa version, sa date d'entrée en vigueur, ses éventuelles révisions et son champ exact.

### Article 15 — chargé de protection des données
Chaque structure responsable du traitement doit désigner un chargé de protection des données, notifier sa nomination à l'INPDP et la publier. Le texte lui confie notamment le registre des opérations, la réception des demandes d'accès, l'organisation des activités internes, un programme d'amélioration, un rapport annuel transmis électroniquement à l'INPDP et publié sur le site de la structure. Des moyens humains et matériels doivent lui être fournis.

**Conséquence PHARM’OS :** le rôle de titulaire de pharmacie, le rôle de Super Admin APEX et le rôle de DPO/chargé de protection sont trois fonctions distinctes. Ne pas les assimiler. Il faut identifier chaque structure juridiquement responsable et vérifier la désignation attendue pour chacune, sans désigner un responsable par hypothèse.

### Questions complémentaires à faire confirmer par écrit
1. Quelle est la portée exacte de l'autorisation de modification du système de traitement prévue à l'article 13, notamment pour patchs de sécurité, maintenance, mises à jour et évolutions logicielles ?
2. Un dossier d'autorisation unique peut-il couvrir le logiciel commun PHARM’OS et les traitements de plusieurs pharmacies, ou faut-il des demandes distinctes par responsable/pharmacie et par périmètre ?
3. Quelles pièces techniques doivent être produites par l'éditeur/sous-traitant et par chaque responsable de traitement ?
4. Quelle est la référence et la version du cahier des charges conjoint de l'article 14 ? Existe-t-il une procédure ou une liste publique des hébergeurs qualifiés/agréés ?
5. L'audit informatique de l'article 14 doit-il être réalisé pour chaque pharmacie, chaque instance SaaS, chaque version majeure, chaque hébergeur ou selon une autre unité ?
6. Les obligations de désignation et publication du chargé de protection de l'article 15 s'appliquent-elles séparément à chaque pharmacie responsable, à l'éditeur ou aux deux selon leurs traitements propres ?

**État :** ces questions ne sont pas envoyées. Aucun audit technique, changement de système, correctif, mise à jour, demande INPDP ou contact externe n'a été exécuté dans le cadre de ce travail documentaire.


## 12. Corroboration par le recueil INPDP hébergé par le Ministère de la Santé — 30/11/2026

Une troisième copie institutionnelle du corpus a été contrôlée : le **Recueil de la protection des données personnelles, INPDP, août 2019**, hébergé sur le domaine du Ministère de la Santé tunisien : https://www.mehat.gov.tn/wp-content/uploads/2024/02/Receuil2019ProtectionDonneesPersonnelles.pdf.

Son sommaire répertorie explicitement la décision n°4 du 5 septembre 2018 sur les données personnelles de santé. Le texte arabe reproduit les articles 1–35. Cette copie apporte une corroboration institutionnelle supplémentaire, indépendante des deux emplacements déjà examinés (recueil INPDP 2021 et copie autonome Ministère de la Justice).

Le contrôle confirme notamment les dispositions des articles 13–16 :
- art.13 : sécurité, interdiction de modification du système sans autorisation INPDP, traçabilité, sauvegardes sécurisées et contrôle des mises à jour/suppressions/communications ;
- art.14 : audit informatique à joindre à la demande d'autorisation, cahier des charges conjoint INPDP/ANSI/INEAS, révision périodique et audit interne ;
- art.15 : chargé de protection désigné, notification et publication, registre, demandes d'accès, programme d'amélioration et rapport annuel ;
- art.16 : hébergement local chez un hébergeur qualifié/agréé selon décision conjointe, contrat approuvé, consentement et garanties de restitution et de confidentialité.

**Limite :** cette compilation officielle supplémentaire confirme la reproduction et la diffusion institutionnelle du texte, mais n'établit pas à elle seule si le cahier des charges conjoint a été publié séparément, révisé, ou si des hébergeurs ont effectivement reçu un agrément. La recherche de ces actes spécifiques reste ouverte.

Source complémentaire : https://www.mehat.gov.tn/wp-content/uploads/2024/02/Receuil2019ProtectionDonneesPersonnelles.pdf.


## 13. Rectification de provenance de la fiche « obligations légales des pharmaciens »

La lecture directe du PDF de huit pages (https://www.ordremedecins-centre.org.tn/fileadmin/contenu/Communiques_divers/INPDP/INPDP_guide_pharmaciens.pdf) a permis de relever sa ligne de source : **le document renvoie explicitement à la publication CNIL NS52** (« Protection des données personnelles — obligations légales des pharmaciens »). Il cite ensuite la loi tunisienne n°2004-63 et la délibération INPDP n°4/2018 comme références locales.

La désignation antérieure « fiche attribuée à l'INPDP » était donc trop affirmative et est corrigée. La qualification retenue est désormais : **fiche métier de source CNIL, hébergée par un Ordre régional tunisien, comportant des références au droit tunisien ; adaptation et statut local à confirmer**. Elle ne constitue pas un acte officiel INPDP ni une preuve d'autorisation.

La fiche décrit les finalités et données métier d'une pharmacie, les destinataires, l'information des patients et des mesures de sécurité. Elle ne suffit pas à établir les règles d'hébergement distant. Pour l'hébergement, la base documentaire utilisée demeure la décision INPDP n°4/2018 (art.16) ; le guide INPDP de recherche en santé est cité uniquement pour les précisions de son propre contexte.


## 14. Mise à jour de l'autorité compétente : ANSI remplacée par l'ANCS — 30/11/2026

Une vérification complémentaire du JORT n°26 du 11 mars 2023 a identifié le décret-loi n°2023-17 du 11 mars 2023 relatif à la cybersécurité, reproduit en français sur le site officiel de l'Agence nationale de la cybersécurité (ANCS) : https://www.ancs.tn/sites/default/files/D%C3%A9cret-loi2023_17-fr.pdf.

Ses dispositions finales sont déterminantes pour lire la décision INPDP n°4/2018 à la date actuelle :
- **Article 27 :** l'Agence nationale de la cybersécurité créée par l'article 4 se substitue à l'Agence nationale de la sécurité informatique (ANSI) créée par la loi n°2004-5 ; ses biens, droits et obligations lui sont transférés.
- **Article 29 :** l'expression « Agence nationale de la sécurité informatique » est remplacée, partout où elle figure dans les textes législatifs et réglementaires, par « Agence nationale de la cybersécurité ».
- **Article 30 :** entrée en vigueur six mois après la publication au JORT du 11 mars 2023, soit le 11 septembre 2023.

**Conséquence de lecture :** lorsque l'article 14 de la décision INPDP n°4/2018 désigne l'ANSI comme signataire du cahier des charges conjoint avec l'INPDP et l'INEAS, cette référence institutionnelle doit être lue en tenant compte de sa substitution légale par l'ANCS depuis le 11 septembre 2023. Le groupe institutionnel à vérifier aujourd'hui est donc **INPDP + ANCS (successeur légal de l'ANSI) + INEAS**, sous réserve de toute réorganisation ou texte ultérieur.

### Distinction impérative entre deux dispositifs
Le décret-loi n°2023-17 prévoit aussi des labels **N-Cloud** et **G-Cloud** attribués par l'ANCS aux fournisseurs d'hébergement/cloud, après avis des ministres concernés (art.12), avec publication par l'ANCS d'une liste des fournisseurs labellisés (art.8).

Ces labels de cybersécurité/cloud ne doivent pas être confondus avec :
1. la qualification/accréditation spécifique d'un hébergeur de données de santé prévue à l'article 16 de la décision INPDP n°4/2018 ;
2. le cahier des charges conjoint de protection des données de santé prévu à l'article 14 de cette décision ;
3. l'approbation INPDP du contrat d'hébergement prévue à l'article 16.

Un fournisseur portant un label N-Cloud ou G-Cloud ne doit donc pas être déclaré automatiquement agréé pour héberger des données personnelles de santé. La réciproque ne doit pas non plus être supposée. Les critères, procédures et éventuels cumuls d'exigences restent à confirmer par les autorités.

### Actions de vérification mises à jour
- obtenir auprès de l'INPDP et de l'ANCS la référence et la version du cahier des charges conjoint prévu à l'article 14 de la décision n°4/2018 ;
- demander si une décision conjointe INPDP/ANCS/INEAS a été publiée ou révisée depuis septembre 2023 ;
- obtenir la liste actuelle des hébergeurs qualifiés/agréés spécifiquement pour les données de santé ;
- liste ANCS des fournisseurs cloud labellisés version 6.1 datée du 17/09/2026 retrouvée ; vérifier l'état actualisé des labels et si un fournisseur labellisé possède aussi l'agrément santé, sans assimiler les deux statuts ;
- clarifier l'articulation des audits et autorisations de l'article 13–14 avec les audits/labels du décret-loi n°2023-17.

**État :** recherches documentaires uniquement. Aucun organisme contacté, aucune demande envoyée, aucun prestataire qualifié, labellisé ou agréé au nom de PHARM’OS.


### Complément de preuve — liste cloud ANCS retrouvée
La liste publique ANCS des fournisseurs cloud labellisés a été retrouvée : version 6.1 datée du 17/09/2026, PDF https://www.ancs.tn/sites/default/files/2026-10/liste-label-cloud-ANCS-fr-071026.pdf. Elle identifie des offres N-Cloud de Tunisie Télécom, Dataxion, RFC, Next Step IT, NEOledge et Focus Technology Solutions, avec leurs périmètres et observations de renouvellement. Certaines lignes signalent des exigences de renouvellement en attente. Cette liste ne démontre aucun agrément spécifique santé au titre de l'article 16 de la décision n°4/2018. Voir l'addendum cybersécurité distinct pour les détails, les dates et les réserves.


### 15. Corroboration institutionnelle complémentaire — CIMS, ANCS et référentiel santé (30/11/2026)

Le document institutionnel INPDP `liens_structures.pdf` (https://www.inpdp.tn/liens_structures.pdf), page 27 « Hôpitaux publics et privés », a été ouvert directement. Il indique dans une note de contexte que l'hébergement du secteur public de santé en Tunisie est assuré par le Centre Informatique du Ministère de la Santé (CIMS), et cite des contrats types/référentiels d'hébergement ainsi qu'un exemple français de certification des hébergeurs de données de santé.

Cette mention CIMS ne vaut pas décision d'agrément au titre de l'article 16, ne couvre pas automatiquement les structures privées, les pharmacies, l'éditeur PHARM’OS ou les environnements SaaS. Le PDF est une ressource de référence/sensibilisation du secteur hospitalier, non un registre officiel d'hébergeurs qualifiés.

Une recherche ciblée complémentaire des domaines institutionnels ANCS et INEAS n'a pas fait apparaître le cahier des charges conjoint santé, une décision conjointe INPDP/ANCS/INEAS, ni un registre ou des décisions individuelles d'agrément santé. Les ressources ANCS retrouvées sur l'audit réglementaire et les labels N-Cloud/G-Cloud concernent la cybersécurité et l'hébergement/cloud au sens général ; elles ne démontrent pas l'agrément spécifique exigé par l'article 16 de la décision n°4/2018.

La substitution de l'ANSI par l'ANCS (décret-loi n°2023-17, art.27 et 29–30, en vigueur depuis le 11/09/2023) est déjà intégrée à la lecture actuelle de l'article 14. L'INEAS demeure le troisième organisme désigné. Aucun élément public consulté dans ce lot ne permet de confirmer qu'une décision conjointe révisée a été publiée après cette substitution.

**Conclusion de recherche, sans extrapolation :** les pièces sont non retrouvées dans le corpus public institutionnel consulté ; leur inexistence n'est pas démontrée. Les demandes de preuve restent : cahier des charges et versions, référence de la décision conjointe, liste officielle des hébergeurs santé, décisions individuelles d'agrément, et clarification des accès distants/support. Aucun contact ou demande d'information n'a été envoyé.


### 16. Vérification complémentaire du CIMS et de son centre de données (30/11/2026)

Le site officiel du CIMS indique qu'il s'agit d'un établissement public à caractère non administratif relevant du ministère de la Santé, créé par la loi n°92-19 du 3 février 1992 (https://www.cims.tn/about-us/). Sa page « Réseaux CIMS » décrit le réseau national de santé, les services d'hébergement de sites web de structures sanitaires et une infrastructure reliant environ 280 structures publiques selon des indicateurs 2020 (https://www.cims.tn/reseaux-cims/).

Le portail officiel des marchés publics HAICOP recense en 2026 l'appel d'offres Tender-101191, « Maintenance du centre de données du CIMS pour 03 ans », publié le 25/03/2026 et mis à jour le 07/08/2026 (https://www.marchespublics.gov.tn/fr/appels-doffres/Tender-101191). Cette source confirme l'existence d'un centre de données et d'un marché de maintenance, non une qualification/agrément d'hébergeur santé selon l'article 16, ni l'approbation INPDP d'un contrat, ni l'admissibilité de pharmacies privées ou d'un éditeur SaaS.

**Conclusion :** CIMS constitue une piste institutionnelle documentée pour le secteur public de santé ; aucune preuve publique examinée ici n'établit son agrément spécifique au titre de l'article 16 pour les traitements officinaux PHARM’OS. Le statut reste à confirmer par la décision d'agrément/qualification, son champ exact, le cahier des charges conjoint et le contrat approuvé INPDP. Aucun contact ou demande n'a été effectué.
