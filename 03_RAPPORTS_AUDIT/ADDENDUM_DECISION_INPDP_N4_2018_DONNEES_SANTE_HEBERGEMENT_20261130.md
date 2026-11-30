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

Le recueil est publié sur le domaine officiel de l’INPDP et contient le texte arabe ainsi qu’une version française. Il s’agit d’une publication institutionnelle de compilation ; ce contrôle n’a pas récupéré séparément le procès-verbal original de la décision, une éventuelle publication JORT autonome ni une confirmation de son état juridique actuel au 30/11/2026.

## 2. Dispositions de la décision n° 4 repérées

La décision n° 4 est datée du 5 septembre 2018 et son titre vise expressément les données personnelles relatives à la santé. Dans le recueil, les dispositions pertinentes sont présentées dans les pages imprimées 60 à 62 (pagination du recueil) :

- **Autorisation préalable :** le traitement des données personnelles relatives à la santé est soumis à l’autorisation préalable de l’INPDP, qui peut différer l’examen jusqu’à consultation de structures spécialisées.
- **Précautions et conservation :** l’INPDP peut fixer des précautions et procédures de protection ; elle fixe par décision une durée maximale de conservation par domaine, et le maintien au-delà de la durée de traitement n’est possible qu’après anonymisation.
- **Communication et transfert :** les opérations de communication ou de transfert de données de santé sont interdites sauf autorisation préalable de l’INPDP.
- **Cas de traitement :** le texte énumère des cas dans lesquels le traitement est possible, notamment par une structure de santé ou du personnel de santé dans le cadre de ses missions, pour des finalités prévues par la loi, ou dans certaines finalités de développement/protection de la santé.
- **Personnes autorisées :** le traitement est réservé aux médecins, au personnel paramédical exerçant sous leur responsabilité, ou aux personnes soumises au secret professionnel en raison de leur fonction dans le domaine médical.
- **Hébergement :** le texte français du recueil énonce l’interdiction d’héberger les données personnelles relatives à la santé hors du territoire tunisien. Il prévoit que, si l’hébergement a lieu en Tunisie, l’hébergeur doit être agréé par les structures concernées et respecter les conditions de sécurité des systèmes et réseaux ; l’INPDP fixe par décision le référentiel applicable à cet hébergement.

Ces éléments sont relevés à partir de la version française du recueil institutionnel et doivent être contrôlés sur le texte arabe et les éventuels actes postérieurs avant toute qualification juridique définitive.

## 3. Incidence potentielle majeure pour PHARM’OS

Cette décision soulève un point bloquant à instruire pour toute architecture PHARM’OS traitant des données de santé :

1. **SaaS et localisation :** l’hébergement hors Tunisie des données personnelles relatives à la santé paraît directement concerné par l’interdiction reproduite dans la décision n° 4. La localisation d’un serveur, d’une sauvegarde, d’un réplica, d’un stockage objet, d’un journal ou d’un service sous-traitant doit être documentée ; le seul emplacement du serveur applicatif ne suffit pas.
2. **On-Prem :** un déploiement chez la pharmacie en Tunisie ne démontre pas à lui seul la conformité de l’hébergeur, des sous-traitants, des sauvegardes, des accès de support ou des transferts éventuels.
3. **Sous-traitance et accès :** les accès distants, l’assistance, l’infogérance, la télémétrie, les outils d’analyse et les transferts à des tiers nécessitent une qualification distincte.
4. **Rétention :** les durées de conservation des données de santé ne doivent pas être fixées uniquement par commodité technique ou par une politique générique ; le texte renvoie à des durées maximales déterminées par domaine.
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
| INPDP-SANTE-01 | Obtenir la décision n° 4/2018 en version arabe originale et identifier toute publication officielle autonome | Non obtenu séparément |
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


## 8. Document ciblé « Obligations légales des pharmaciens » attribué à l’INPDP

Une copie PDF de huit pages intitulée **« Protection des données personnelles — obligations légales des pharmaciens »** a été retrouvée sur le site du Conseil régional de l’Ordre des médecins du Centre :  
https://www.ordremedecins-centre.org.tn/fileadmin/contenu/Communiques_divers/INPDP/INPDP_guide_pharmaciens.pdf

Le document se présente comme une fiche/standard relatif à la gestion informatisée de la pharmacie et à l’analyse statistique de ses ventes. Il cite expressément la loi organique n° 2004-63 et la délibération INPDP n° 4 du 5 septembre 2018. La copie consultée ne provient pas du domaine INPDP ; son origine éditoriale exacte, sa date et son statut de diffusion officielle doivent être confirmés auprès de l’INPDP ou du CNOPT. Elle est donc traitée comme une source professionnelle attribuée à l’INPDP, non comme un acte normatif autonome.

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

**Limites :** la copie disponible ne suffit pas à démontrer qu’il s’agit de la version actuellement applicable, ni que ses modalités correspondent à chaque configuration SaaS/On-Prem. Les destinataires et transmissions qu’elle énumère ne constituent pas une autorisation générale de transfert ou de communication. La durée qu’elle évoque doit être lue avec la décision n° 4/2018, la loi organique et toute décision INPDP postérieure.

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
