# PHARM'OS — Dossier de sources juridiques repérées : protection des données

**Date de recherche :** 30/11/2026  
**Points concernés :** R1, R5, R10, R16, R20, R22, R29, R50, R52, R53 et R55.  
**Portée :** première collecte ciblée des textes tunisiens sur les données personnelles. Ce dossier n'est pas un avis juridique et ne clôt aucun point R.

## 1. Sources identifiées

1. **Loi organique n° 2004-63 du 27 juillet 2004**, portant sur la protection des données à caractère personnel. Le PDF hébergé par le ministère tunisien de la Justice reproduit le texte publié au JORT n° 61 du 30 juillet 2004, pages 1988–1997 :  
   https://www.justice.gov.tn/fileadmin/medias/organisation_juridictionelle/Loi2004_63fr.pdf
2. **Page officielle « Textes » de l'INPDP** : elle référence la loi organique n° 2004-63 et les décrets n° 2007-3003 et n° 2007-3004, et annonce un recueil de textes de protection des données :  
   https://www.inpdp.tn/Texte.html
3. **Décret n° 2007-3004 du 27 novembre 2007**, relatif aux conditions et procédures de déclaration et d'autorisation. Le texte consulté indique JORT n° 96 du 30 novembre 2007, pages 4039–4041 ; la page INPDP répertorie ce décret. Transcription consultée :  
   https://legislation-securite.tn/latest-laws/decret-n-2007-3004-du-27-novembre-2007-fixant-les-conditions-et-les-procedures-de-declaration-et-dautorisation-pour-le-traitement-des-donnees-a-caractere-personnel/
4. **JORT n° 96/2007** : notice de l'édition officielle qui recense les décrets 2007-3003 et 2007-3004. L'accès au PDF complet nécessite une connexion sur le portail :  
   https://jort.tn/view/journal-officiel/fr/2007/096/

**Limite de vérification :** les sources ci-dessus identifient le corpus juridique et les références de publication. Le présent contrôle n'a pas encore constitué un dossier certifié de copies JORT ni vérifié de manière exhaustive tous les textes modificatifs ou interprétations postérieures. L'INPDP doit confirmer le droit actuellement applicable au scénario PHARM'OS.

## 2. Articles pertinents et incidence sur PHARM'OS

| Référence | Ce que prévoit le texte consulté | Points concernés | Incidence / question à faire confirmer |
|---|---|---|---|
| Loi 2004-63, art. 4–6 | Définition large des données personnelles, incluant l'identification indirecte ; définition du responsable du traitement et du sous-traitant. | R1, R16, R22, R29, R50, R52 | Des données dites agrégées peuvent rester personnelles si une personne est identifiable directement ou indirectement. Qualifier les rôles selon qui détermine les finalités et moyens et qui traite pour le compte d'autrui. |
| Loi, art. 7–8 | Déclaration préalable de principe ; dossier d'autorisation dans les cas prévus par la loi, avec finalités, données, bénéficiaires, lieu/durée de conservation, sécurité et interconnexions. | R1, R10, R16, R52 | Décrire précisément les traitements PHARM'OS, les acteurs, les flux et les lieux de stockage ; ne pas réduire le dossier à une déclaration générique d'éditeur. |
| Loi, art. 14–15 | Les données de santé font partie des catégories particulières, mais leur traitement est renvoyé au régime spécifique du chapitre V ; l'article 15 prévoit une exception pour les données de santé dans le régime général d'autorisation de l'article 14. | R1, R16 | À lire avec les articles 62–65 et le décret 2007-3004, notamment son article 11 ; voir la question d'articulation ci-dessous. |
| Loi, art. 18–19 | Obligation de prendre les précautions nécessaires de sécurité ; exigences comprenant notamment contrôle d'accès, prévention des modifications/consultations non autorisées, vérification a posteriori des accès et sauvegardes sécurisées. | R1, R10, R16, R52, R55 | Les exigences de journalisation, contrôle d'accès et sauvegarde ont un fondement textuel à analyser ; la conformité réelle doit être vérifiée techniquement et contractuellement, pas supposée. |
| Loi, art. 20 | La sous-traitance doit être encadrée par contrat ; le responsable choisit le sous-traitant avec diligence ; le sous-traitant agit dans les limites autorisées et doit disposer des moyens techniques appropriés ; responsabilité civile du responsable et du sous-traitant. | R1, R16, R29, R52, R55 | Contrat APEX/officine et chaîne des sous-traitants indispensables ; définir précisément les opérations confiées, les agents, les lieux, les garanties et la fin de prestation. |
| Loi, art. 22–23 | Le responsable/personne morale et ses agents, ainsi que le sous-traitant et ses agents, sont visés par des conditions de nationalité tunisienne, résidence en Tunisie et absence d'antécédents judiciaires ; confidentialité maintenue après la fin du traitement. | R1, R16, R52, R55 | **Point critique à faire interpréter par écrit** : application à la personne morale, au représentant, aux agents techniques et aux sous-traitants étrangers dans un SaaS ; ne pas supposer que le contrat seul règle cette question. |
| Loi, art. 24–26 | Cessation définitive d'activité du responsable/sous-traitant : information de l'Instance trois mois avant ; mécanismes de conservation, communication ou destruction en cas de cessation/faillite/dissolution. | R52, R53, R55 | Prévoir la cessation d'APEX ou de l'officine, la continuité d'accès, l'export, le sort des données et la notification INPDP, selon le cas juridique exact. |
| Loi, art. 31–40 | Information préalable sur les données, finalités, responsable, destinataires, droits, durée et pays de transfert ; droit d'accès/copie/rectification ; délais et modalités définis par les articles concernés. | R20, R29, R50, R54 | Le parcours droits des personnes doit couvrir patient, client et salarié selon le traitement, avec preuve des demandes, réponse, rectification et éventuel gel en cas de litige. |
| Loi, art. 45 | Les données sont détruites à l'expiration de la durée inscrite dans la déclaration/autorisation ou prévue par des lois spécifiques, lorsque la finalité est réalisée ou lorsque les données deviennent inutiles ; le texte prévoit un procès-verbal par huissier et en présence d'un expert désigné par l'Instance. | R5, R25, R41, R53, R55 | **Point critique** : la suppression PHARM'OS ne peut être conçue sur la seule base d'un bouton de purge ou d'une double validation interne. Faire confirmer le champ d'application, les modalités pratiques et l'application aux sauvegardes, copies et bases SaaS multi-officines. |
| Loi, art. 47 | Communication à des tiers en principe soumise au consentement exprès écrit, sous réserve des exceptions prévues par la loi et des autorisations de l'Instance. | R22, R29, R50, R52 | Chaque flux vers assureur, prestataire ou autre tiers doit être qualifié selon finalité, base légale, destinataire et éventuelle formalité. |
| Loi, art. 50–52 | Transfert à l'étranger soumis aux conditions de protection adéquate ; l'article 52 exige l'autorisation de l'Instance pour le transfert. | R10, R16, R22, R29, R50, R52, R55 | Tout transfert de données personnelles à un hébergeur, support, OCR, LLM ou assureur étranger doit être inventorié et soumis à la formalité applicable avant activation. Vérifier si des données réellement anonymisées sortent du champ. |
| Loi, art. 62–65 | Conditions spécifiques de traitement des données de santé ; l'article 63 réserve le traitement aux médecins ou aux personnes soumises, en raison de leur fonction, au secret professionnel ; l'article 64 limite la durée au nécessaire. | R1, R16, R47, R54 | Faire qualifier le rôle des pharmaciens, collaborateurs, APEX et agents techniques. La seule présence d'un consentement ou d'un contrat ne répond pas à toutes les conditions. |
| Décret 2007-3004, art. 8 | Le formulaire de déclaration comprend les identités du responsable, du sous-traitant et de leurs agents, les finalités, données, lieux, destinataires, conservation, sécurité et déclaration des conditions de nationalité/résidence/antécédents. | R1, R10, R16, R52, R55 | Préparer une cartographie exacte des personnes morales, agents, sous-traitants, lieux et flux avant toute déclaration. |
| Décret 2007-3004, art. 9 | L'INPDP examine la déclaration dans un délai d'un mois ; l'absence d'opposition dans ce délai vaut acceptation. | R1 | Ne pas confondre le régime de déclaration avec celui d'autorisation. |
| Décret 2007-3004, art. 11–12 | Le décret prévoit une autorisation préalable notamment pour le transfert à l'étranger, certaines communications à des tiers, et le traitement de données concernant la santé ; absence de réponse dans le délai d'un mois vaut refus implicite. | R1, R10, R16, R22, R29, R50, R52 | **Question d'articulation à traiter en priorité** avec les articles 15 et 62–65 de la loi : le décret vise l'autorisation pour le traitement de données de santé alors que la loi prévoit un régime spécifique et une exception à l'article 15. Ne pas choisir une lecture unilatérale ; obtenir une position écrite INPDP/juriste. |

## 3. Questions critiques à adresser à l'INPDP et au juriste

1. **Formalité santé :** pour le traitement PHARM'OS d'ordonnances et de données de dispensation, quelle formalité exacte s'applique au regard des articles 7, 14–15 et 62–65 de la loi et des articles 8–12 du décret 2007-3004 ? Déclaration, autorisation, ou formalités distinctes selon les finalités et les flux ?
2. **Secret professionnel :** quelles catégories d'agents d'une officine et de l'éditeur peuvent légalement intervenir sur des données de santé au sens de l'article 63 ? Les agents techniques APEX, support, hébergeur, OCR et sous-traitants sont-ils admissibles et sous quelles conditions ?
3. **Article 22 :** comment les conditions de nationalité, résidence et antécédents s'appliquent-elles à une société éditrice, son représentant légal, ses agents, les prestataires étrangers et les agents de ces prestataires ?
4. **SaaS et hébergement :** quelles localisations, sauvegardes, accès de support, interconnexions et transferts sont permis, et quelle autorisation préalable doit être obtenue pour chaque pays/acteur ?
5. **Agrégats/LLM :** à quelles conditions un agrégat peut-il être considéré comme non personnel ; quel niveau de risque de réidentification est examiné ; un transfert vers un fournisseur LLM étranger nécessite-t-il une autorisation dans le scénario précis ?
6. **Destruction :** comment appliquer l'article 45 aux bases séparées par pharmacie, copies de sauvegarde, exports, archives et fin de contrat ? Le procès-verbal par huissier et l'expert désigné par l'INPDP sont-ils requis pour chaque suppression ou selon quelles modalités ?
7. **Rôles :** dans l'architecture APEX/officine, qui est responsable du traitement, sous-traitant ou bénéficiaire pour chaque finalité : dossier patient, dispensation, journal, support, facturation, paie, OCR et LLM ?

## 4. Conséquences immédiates pour le dossier PHARM'OS

- Le dossier R1 doit désormais citer explicitement les articles 7, 14–15, 20, 22–23, 62–65 et le décret 2007-3004 art. 8–12, avec une réserve sur leur articulation.
- R10/R16/R22 ne peuvent pas être limités à une simple question de pays d'hébergement : le transfert de données personnelles à l'étranger est soumis à autorisation selon l'article 52 et le décret art. 11.
- R20 doit intégrer les articles 31–40 et les délais de demande/copie/rectification pertinents, sous réserve de validation juridique de leur application à chaque catégorie de personne.
- R53 doit intégrer l'article 45 et les règles de cessation des articles 24–26 ; la suppression et la destruction des sauvegardes doivent être traitées comme un dossier juridique et opérationnel à part entière.
- R52/R55 doivent documenter la nationalité/résidence/antécédents des acteurs concernés, la confidentialité, la sécurité, les accès et les contrats de sous-traitance.
- Ces constats renforcent la priorité de PD-06 et peuvent imposer un avis juridique bloquant avant l'activation SaaS/On-Prem des traitements concernés.

## 5. Conclusion et statut

**Source officielle de la loi identifiée ; corpus d'application partiellement identifié ; interprétation PHARM'OS non acquise.** Les décrets 2007-3003/3004 sont référencés par l'INPDP ; le texte consulté du décret 3004 fournit des exigences concrètes à intégrer au dossier. Le manuel de procédures INPDP et le formulaire santé établissent une voie administrative concrète (déclaration générale + demande d'autorisation santé jointe) ; l'articulation juridique entre l'article 15 de la loi et l'article 11 du décret reste à faire confirmer pour le scénario PHARM'OS. L'application de l'article 22 aux agents/sous-traitants et les modalités de destruction de l'article 45 nécessitent également une réponse écrite de l'INPDP et un avis juridique.

**R1, R5, R10, R16, R20, R22, R29, R50, R52, R53 et R55 restent OUVERTS.** Aucun statut R n'est modifié ; aucune autorisation n'est réputée obtenue.


## 6. Complément de source — secret professionnel pharmaceutique

Une pièce supplémentaire précise le périmètre des professionnels pharmaceutiques :

- La page officielle DPM « Réglementation de la Pharmacie Privée » référence la loi n° 73-55 du 3 août 1973 organisant les professions pharmaceutiques, telle que modifiée, et le décret n° 75-835 du 14 novembre 1975 portant code de déontologie pharmaceutique : https://dpm.tn/accueil/reglementation/28-banner/168-reglementation-de-la-pharmacie-privee
- Le texte du code de déontologie hébergé par le Conseil national de l'Ordre des pharmaciens indique à l'article 10 que le secret professionnel s'impose à tous les pharmaciens, sauf dérogations légales ; l'article 1 rend le code applicable aux pharmaciens inscrits au tableau : https://cnopt.tn/wp-content/uploads/2023/07/code-de-deontologie.pdf
- L'article 12 du même code précise l'exercice personnel de la pharmacie et la surveillance attentive par le pharmacien de tous les actes pharmaceutiques qu'il n'accomplit pas lui-même.

**Portée limitée :** ces dispositions étayent que les pharmaciens sont soumis au secret professionnel et éclairent l'article 63 de la loi 2004-63. Elles ne démontrent pas à elles seules que les préparateurs, autres salariés, agents informatiques APEX, hébergeurs ou prestataires OCR/LLM sont des personnes soumises « en raison de leur fonction » au secret professionnel au sens de cet article. Ce point reste à faire confirmer par l'INPDP et un juriste ; ne pas assimiler automatiquement tous les collaborateurs de l'officine ou de l'éditeur aux pharmaciens.

**Conséquence R1/R19/R37/R52 :** ajouter le pharmacien au périmètre des personnes explicitement soumises au secret professionnel ; obtenir la qualification juridique distincte des autres catégories de personnel et des agents/sous-traitants APEX. Aucun statut R n'est modifié.


## 7. Complément décisif — procédure INPDP santé et transfert (30/11/2026)

Deux ressources directement publiées par l'INPDP précisent la procédure administrative à suivre :

1. **Manuel de procédures INPDP, octobre 2021** : https://www.inpdp.tn/Manuel_procedures_INPDP.pdf
   - Le manuel reconnaît lui-même que certains textes législatifs et réglementaires présentent des imprécisions ou contradictions, et que certaines étapes sont organisées par la pratique de l'Instance (§ introductif, p. 4 ; PDF lignes 77–80).
   - Il reproduit la procédure déclaration/autorisation et l'article 11 du décret 2007-3004 (PDF lignes 315–385).
   - Il prévoit un dossier spécifique d'autorisation de traitement des données de santé et les pièces justificatives à joindre selon le cas : document/accusé de la DPM lorsque requis, pièces de recherche/éthique si applicables, information et consentement, et charte éthique des employés traitant des données de santé (PDF lignes 464–480).
   - Le manuel précise que, publié au public, il lie l'INPDP dans l'application de ses procédures (PDF lignes 97–98). Il date d'octobre 2021 : demander confirmation que les formulaires et modalités n'ont pas changé depuis.
2. **Formulaire officiel INPDP « Demande d'autorisation préalable au traitement de données de santé »** : https://www.inpdp.tn/sante.pdf
   - L'intitulé identifie une demande d'autorisation préalable (PDF p. 1, lignes 2–4) et précise qu'il doit impérativement être joint à la déclaration de traitement des données personnelles (PDF p. 1, lignes 28–29).
   - Il demande des informations sur responsables, sous-traitants, personnes concernées, données, finalités, durées, équipements, serveurs locaux/distants, destinataires, accès, sauvegarde, destruction, intrusion, journalisation, chiffrement, intégrité et sécurité du transport (PDF p. 1–4, lignes 30–113).
   - Il contient une déclaration sur l'honneur concernant notamment la nationalité tunisienne, l'absence d'antécédents et la résidence des responsables/sous-traitants (PDF p. 4, lignes 124–130).
3. **Formulaire officiel INPDP « Demande d'autorisation préalable de transfert de données vers l'étranger »** : https://www.inpdp.tn/transfert.pdf
   - Le formulaire est expressément une demande préalable de transfert vers l'étranger (PDF p. 1, lignes 2–4) ; il identifie le destinataire, le pays, la nature du partenaire (filiale, sous-traitant, partenaire), les catégories de données transférées et les garanties (PDF p. 1–2, lignes 16–26 et 58–68).
   - Il demande une déclaration sur l'honneur relative notamment à la nationalité tunisienne, à la résidence et à l'absence d'antécédents pour les acteurs visés (PDF p. 2, lignes 40–55).

**Conclusion opérationnelle affinée :** pour un traitement PHARM'OS portant sur des données de santé, le dossier administratif INPDP à préparer comprend au minimum la déclaration générale et le formulaire spécifique de demande d'autorisation santé, ce dernier étant explicitement annoncé comme devant être joint à la déclaration. Pour tout transfert de données personnelles à l'étranger, un formulaire distinct d'autorisation préalable existe. Cette procédure publiée est plus précise que l'hypothèse initiale « déclaration/autorisation ». Elle ne signifie pas que PHARM'OS a déjà déposé ou obtenu ces autorisations ; le formulaire en vigueur, les pièces exactes, le traitement de dispensation en officine et les acteurs admissibles doivent être confirmés directement auprès de l'INPDP.

**Conséquence de conception :** le formulaire santé constitue une checklist officielle de cadrage à intégrer au dossier de conformité (flux, sous-traitants, serveurs distants, destinataires, sauvegarde, destruction, journalisation, chiffrement, authentification). L'application des articles 22 et 63 aux agents non pharmaciens et prestataires APEX reste à instruire. R1/R10/R16/R22/R52/R53/R55 restent ouverts.
