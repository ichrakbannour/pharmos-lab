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
