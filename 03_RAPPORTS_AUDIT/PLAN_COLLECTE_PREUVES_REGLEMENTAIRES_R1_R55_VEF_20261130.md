# PHARM'OS — Plan opérationnel de collecte et de contrôle des preuves réglementaires R1–R55 / VEF-01–VEF-13

**Date :** 30/11/2026  
**Dépôt :** `ichrakbannour/pharmos-lab`  
**Branche :** `audit/remediation-documentaire-20261130`  
**Version :** candidate v1.0  
**Objet :** convertir les lacunes documentaires identifiées en demandes de pièces, responsabilités de collecte, critères d'acceptation et dépendances traçables.  
**Portée :** plan documentaire uniquement. Aucun courrier n'est envoyé, aucune autorisation n'est déposée, aucun statut R/VEF n'est fermé et aucune fonction PHARM'OS n'est activée.

## 1. Règles d'exécution

1. **Une source n'est pas une preuve de conformité PHARM'OS.** Conserver séparément le texte général, la réponse officielle propre au scénario, le contrat réel, l'autorisation/dépôt et la validation produit.
2. Chaque pièce reçue reçoit un identifiant, un émetteur, une date de signature/publication, une date d'effet, une version, une langue, un périmètre, un lien d'origine, une empreinte SHA-256, un statut d'authenticité et une personne chargée du contrôle.
3. Ne jamais déduire une réponse d'une absence de publication trouvée par recherche web. Une recherche négative n'est pas une preuve d'inexistence.
4. Les interlocuteurs proposés ci-dessous sont des points de contact institutionnels à confirmer ; aucun nom, adresse email ou coordonnées ne sont inventés.
5. Les demandes doivent viser une réponse écrite, datée et attribuable. Une réponse orale, presse, syndicat ou pratique officinale reste un indice, pas un acte probant.
6. La clôture d'un point R/VEF exige : source primaire complète, chaîne des modifications, champ/dates d'effet, analyse de portée PHARM'OS, contrats/autorisations spécifiques si nécessaires, puis validation séparée du PO lorsque le périmètre produit est concerné.
7. L'option B demeure inchangée : CNAM/mutuelles en tiers payant hors V1. Aucune collecte ne vaut autorisation d'implémenter ou d'activer.

## 2. Registre de collecte R1–R55

Les critères ci-dessous sont des critères de dossier probant, non des conclusions juridiques. Priorités : **P0** = préalable de conformité ou sécurité avant le périmètre concerné ; **P1** = requis avant le lot fonctionnel concerné ; **P2** = futur/hors V1.

| Point | Pièce exacte à obtenir / produire | Autorité / partie à solliciter | Preuve de réception et critère de clôture documentaire | Dépendance / priorité |
|---|---|---|---|---|
| R1 | Dossier de traitement SaaS : finalités, catégories de données, rôles responsable/sous-traitant, formalités et décision/avis INPDP propre au montage | INPDP ; juriste données/santé | Accusé de dépôt + décision/avis écrit ou justification juridique formalisée des formalités applicables ; dossier complet versionné | SaaS, tenant isolé ; P0 |
| R2 | Textes JORT consolidés et matrice des mentions obligatoires par catégorie d'ordonnance | DPM ; CNOPT | Copies officielles + tableau article/catégorie/champ/exception/date d'effet ; réponse écrite sur cas non tranchés | Prescription/dispensation ; P0 |
| R3 | Textes et instructions en vigueur sur validité, délais, renouvellements, occurrences et reliquats par type d'ordonnance | DPM ; juriste pharmaceutique | Corpus complet + matrice des délais avec dates d'effet et cas d'exception | Moteur ordonnance ; P0 |
| R4 | Textes de substitution et répertoire officiel des groupes génériques, avec licence, version et dates d'effet | DPM ; CNOPT ; détenteur officiel à confirmer | Source primaire + licence/conditions de réutilisation + concordance produit/dosage/forme | Catalogue/substitution ; P0 |
| R5 | Règles de conservation par type de pièce/donnée, archivage, anonymisation, destruction et gel contentieux | INPDP ; DPM/CNOPT ; DGI ; expert-comptable | Tableau de rétention sourcé par finalité et point de départ ; procédure de destruction autorisée/traçable | Archivage, purge, fin de contrat ; P0 |
| R6 | Textes sur valeur probante du scan, signature/horodatage, intégrité, archivage et maintien de l'original | DPM ; CNOPT ; autorité compétente en signature/archivage à confirmer ; juriste | Texte primaire + avis écrit sur chaque catégorie d'ordonnance ; conclusion explicite scan remplaçant ou complétant l'original | OCR/scan/archivage ; P0 |
| R7 | Modèles/instructions officielles sur mentions post-délivrance, cachet, date, quantité, numéro d'ordre | DPM ; CNOPT | Modèles officiels datés + matrice par catégorie et exemple de conformité | Annotation ordonnance/journal ; P0 |
| R8 | Référentiel officiel prescripteurs et base juridique d'accès/réutilisation de l'identifiant professionnel | Ordre des médecins ; ministère compétent ; INPDP | Référentiel source + autorisation/conditions d'accès + finalité validée | Identification prescripteur ; P1 |
| R9 | Textes déontologiques et avis INPDP sur statistiques nominatives par prescripteur, petits effectifs et réutilisations | INPDP ; CNOPT ; Ordre des médecins | Avis écrit couvrant finalités, destinataires, seuils et restrictions ; analyse de réidentification | BI / tableaux de bord ; P1 |
| R10 | Décisions/formalités d'hébergement et transfert : pays, sous-traitants, sauvegardes, support distant et accès hors Tunisie | INPDP ; ministère Santé selon compétence ; hébergeur | Dossier de flux + décision/autorisation/avis écrit applicable au schéma réel + contrats et localisation attestée | SaaS, sauvegardes, support ; P0 |
| R11 | Textes, calendrier, format, signature et spécifications officielles de l'ordonnance électronique | Ministère Santé ; DPM ; CNOPT | Texte/feuille de route publiée et spécification versionnée ; sinon preuve écrite qu'aucun dispositif officiel n'est disponible à date | Futur e-prescription ; P2 |
| R12 | Convention CNAM actuelle, avenants complets, conditions d'adhésion et cahier des charges télétransmission | CNAM ; ministère Affaires sociales ; SPOT/CNOPT en complément | Copies JORT arabes + conventions signées + confirmation écrite de la version et date d'effet ; aucune conclusion depuis une annonce | CNAM hors V1 ; P2 |
| R13 | Dossier réglementaire complet par pays cible (santé, données, fiscalité, professions, produits) | Autorités et juristes locaux ; INPDP pour transferts depuis Tunisie | Dossier pays daté et signé par conseil local ; aucun pays déclaré supporté avant clôture | Internationalisation ; P2 |
| R14 | Textes sur retours patients, chaîne du froid, intégrité, lots, péremption, médicaments réglementés et destruction | DPM ; CNOPT | Texte primaire + procédure officielle par catégorie ; aucune remise en stock sans base explicite | Retours/quarantaine ; P0 |
| R15 | Textes/avis sur correction, annulation et effet sur l'ordonnance déjà délivrée ou partiellement exécutée | DPM ; CNOPT ; juriste | Cas-types officiels ou avis écrit, lien avec registre et conservation des preuves | Annulations/rectifications ; P1 |
| R16 | Dossier complet des sous-traitants et destinataires, contrats, finalités, responsabilités et formalités INPDP | INPDP ; juriste ; fournisseurs concernés | Contrats signés + registre sous-traitants + formalités/avis applicables et preuve de dépôt | SaaS, OCR/IA, support ; P0 |
| R17 | Textes et tableaux officiels de substances/ordonnances réglementées, prescription, délivrance, registres et conservation | DPM ; CNOPT ; JORT | Corpus arabe officiel complet, tableau par substance et concordance des règles opérationnelles | Registre réglementés ; P0 |
| R18 | Textes sur renouvellement, fractionnement, délivrance partielle et reliquats pour catégories réglementées | DPM ; CNOPT | Articles et circulaires en vigueur + matrice de scénarios/quantités/délais | Prescription/délivrance ; P0 |
| R19 | Textes sur mentions, signatures, cachets, nombre d'exemplaires et registres spéciaux | DPM ; CNOPT | Modèles officiels datés et matrice par substance/catégorie | Ordonnance/registre ; P0 |
| R20 | Règles de rétention et suppression des données personnelles et pièces pharmaceutiques, y compris sauvegardes | INPDP ; DPM/CNOPT ; juriste | Avis écrit + matrice de rétention et procédure d'effacement/destruction documentée | Purge et fin de contrat ; P0 |
| R21 | Textes et avis sur gestion des prescriptions non conformes, suspicion, refus de délivrance et escalade | DPM ; CNOPT | Procédure officielle datée et critères de décision humaine/traçabilité | Alertes et refus ; P1 |
| R22 | Textes/avis sur statistiques, anonymisation, données indirectement identifiantes et usages secondaires | INPDP ; juriste | Avis écrit sur seuils, risques de réidentification, finalités et mesures | BI multi-pharmacies ; P0 |
| R23 | Avenants 1–4, textes JORT arabes intégraux, annexes signées, avenant post-2023 éventuel, statut conventionnel au 30/11/2026 et notification de suspension/reprise | CNAM ; ministère Affaires sociales ; SPOT/CNOPT en complément | Dossier de chaîne contractuelle complet + confirmation CNAM/Ministère datée ; voir §3 | Tiers payant CNAM hors V1 ; P2 |
| R24 | Procédure actuelle de remboursement assuré et pièces requises par scénario, distincte du tiers payant | CNAM ; ministère Affaires sociales | Formulaire officiel, liste de pièces, délais, canal, accusé de réception et recours, avec date d'effet | Remboursement assuré ; P1 |
| R25 | Durées de conservation des ordonnances, factures, décomptes et pièces CNAM/mutuelles par finalité | CNAM/organismes ; DGI ; expert-comptable ; INPDP | Tableau de rétention sourcé, point de départ et exceptions ; rapproché de R5/R20 | Archivage ; P1 |
| R26 | Textes fiscaux et spécifications TTN/El Fatoora sur facture aux organismes, TVA, timbre et e-facturation | DGI ; TTN ; expert-comptable | Réponse officielle sur champ, dates d'effet et catégories ; modèle de facture validé par expert | Facturation ; P1 |
| R27 | Documentation d'API/portail et convention d'accès à la vérification des droits assurés | CNAM ; assureur concerné | Spécification officielle, habilitation, authentification, SLA, fraîcheur et procédure de panne | Vérification droits ; P2 |
| R28 | Texte et procédure sur refacturation au patient d'un rejet, information, délais et recours | CNAM/organisme ; DGI selon effet ; juriste | Avis écrit couvrant motifs, consentement/information, contestation et impossibilité de transfert automatique | Rejets ; P2 |
| R29 | Base légale et formalités INPDP pour transmission de données santé à chaque assureur/mutuelle | INPDP ; assureur/mutuelle ; juriste | Avis/décision et convention de transmission minimisée, finalités et garanties | Flux de données santé ; P2 |
| R30 | Formulaire/procédure CNAM actuelle pour remboursement par l'assuré après paiement intégral | CNAM ; ministère Affaires sociales | Instructions officielles datées, pièces, délais, canal, accusé et recours | Remboursement assuré ; P1 |
| R31 | Référentiel CNAM des médicaments remboursables, VEIC, taux, plafonds, prix de référence et historiques | CNAM ; ministère Santé/DPM ; détenteur de chaque référentiel | Fichier officiel daté, empreinte, version, date d'effet, historique et conditions de réutilisation | Remboursement futur ; P2 |
| R32 | Avis écrit sur comptabilisation des créances, rejets, retenues, provisions et rapprochements organisme | Expert-comptable ; DGI si fiscalité | Note signée sur schéma comptable, comptes, pièces et corrections ; aucune écriture activée sur simple convention historique | Comptabilité ; P2 |
| R33 | Dossier juridique et technique par pays/organisme payeur hors Tunisie | Autorités et juristes locaux ; INPDP | Dossier pays complet, conventions, référentiels et spécifications ; validation locale | Internationalisation ; P2 |
| R34 | Textes/procédures officiels de retour patient et réintégration par catégorie, chaîne du froid et intégrité | DPM ; CNOPT | Avis écrit et matrice des cas autorisés/interdits ; procédure de quarantaine et décision humaine | Stock/retours ; P0 |
| R35 | Textes sur retour, destruction et traçabilité des substances réglementées | DPM ; CNOPT | Procédure officielle par tableau/substance, pièces, témoins, délais et registres | Registre réglementés ; P0 |
| R36 | Procédure de rectification d'une erreur de registre après sortie sans retour physique | DPM ; juriste | Avis écrit, cas-type, justificatifs et autorité habilitée ; trace non effaçable | Registre réglementés ; P0 |
| R37 | Liste légale des actes délégables, qualifications, supervision et responsabilités | CNOPT ; DPM ; juriste | Réponse écrite sur tâches par qualification et supervision ; décisions PO conservées séparément | RH/permissions pharmaceutiques ; P1 |
| R38 | Textes et doctrine DGI sur avoirs, annulations, TVA/timbre, numérotation et facture électronique | DGI ; TTN ; expert-comptable | Textes primaires + réponse écrite sur avoir officinal et date d'effet | Avoirs/annulations ; P1 |
| R39 | Textes sur validité, prescription et expiration d'un avoir client | DGI ; juriste ; expert-comptable | Règle écrite par nature d'avoir ; aucun solde expiré automatiquement sans fondement | Avoirs ; P1 |
| R40 | Contrat commerçant/acquéreur, conditions TPE, remboursement, annulation, délai et canal | Banque acquéreur ; prestataire monétique ; officine pilote | Contrat signé + conditions tarifaires/procédures + test contractuel à venir séparément | Paiements carte ; P1 |
| R41 | Règles de conservation des justificatifs de vente, annulation, retour, avoir et paiement | DGI ; expert-comptable ; INPDP ; juriste | Tableau de rétention multi-finalités avec pièces et durées exactes | Audit/archivage ; P1 |
| R42 | Nomenclature officielle des catégories produits, obligations de traçabilité, matériovigilance/cosmétovigilance | DPM ; ministère Santé ; autorités sectorielles | Textes et nomenclature officielle par catégorie, dates d'effet et obligations | Catalogue national ; P1 |
| R43 | Référentiels officiels AMM, génériques, classes thérapeutiques, arrêt commercialisation et licence ATC éventuelle | DPM ; ANMPS ; PCT ; détenteur ATC | Fichiers datés, licence, historique, empreinte et politique de mise à jour | Catalogue/référentiels ; P1 |
| R44 | Corpus fiscal JORT 2023–2026 sur taux TVA, timbre, catégories, services et facturation | DGI ; expert-comptable | Tableau taux/catégorie/date d'effet/source primaire et avis sur cas officinal ; ne pas universaliser 7 % | Ventes/factures ; P0 |
| R45 | Textes seuils d'immobilisation, durées et méthodes d'amortissement, composants et mise en service | DGI ; expert-comptable ; OECT | Note écrite signée et corpus de textes applicable | Immobilisations ; P1 |
| R46 | Plan comptable, journaux, inaltérabilité, numérotation, export et pré-comptabilité | OECT ; expert-comptable ; DGI si fiscal | Avis écrit sur exports PHARM'OS, pièces et exigences d'intégrité | Comptabilité ; P1 |
| R47 | Textes et liste des prestations pharmaceutiques autorisées, qualifications, supervision, tarification et traçabilité | Ministère Santé ; DPM ; CNOPT | Liste officielle par prestation et personnel autorisé ; avis écrit sur services sans données cliniques | Services officinaux ; P1 |
| R48 | Textes/avis sur titulaire, pharmacien ADMIN, gérant, assistant, délégations et validation distante | CNOPT ; ministère Santé/DPM ; juriste | Avis écrit sur séparation des rôles et pouvoirs ; analyse distincte de D72/D73 | Gouvernance officine ; P1 |
| R49 | Textes DGI sur dates de facturation, annulation, clôture, garde après minuit et rattachement comptable | DGI ; expert-comptable | Réponse écrite et cas-types validés ; distinction date calendaire/date exploitation | Caisse/fiscalité ; P1 |
| R50 | Formalités INPDP pour données RH/paie, sous-traitance, communication et agrégats multi-officines | INPDP ; juriste ; expert-comptable/paie | Dossier de traitement et avis/décision écrite couvrant article 16 et conditions de l'article 22 | RH et analytics ; P0 |
| R51 | Sources officielles de prix réglementés, marges et affichage, y compris dates d'effet et catégories | PCT ; ministère Commerce ; DPM | Circulaires/actes originaux, référentiel daté et historique, périmètre humain/vétérinaire | Catalogue/prix ; P1 |
| R52 | Qualification juridique de l'éditeur/APEX, accès SUPERADMIN, intervention, contrats, formalités et journalisation | INPDP ; juriste ; pharmacies cocontractantes | Avis écrit + clauses signées + procédure d'accès exceptionnel, nominatif, temporaire, motivé et audité | Gouvernance SaaS ; P0 |
| R53 | Conservation avant suppression, sort des sauvegardes, export, gel contentieux et certificat de destruction | INPDP ; DPM/CNOPT ; DGI ; OECT ; juriste | Matrice de rétention + procédure de fin de contrat et destruction conforme, avis écrit sur sauvegardes | SaaS/On-Prem ; P0 |
| R54 | Base légale de la trace nominative minimale des services, information, finalité et durée | INPDP ; CNOPT ; juriste | Avis écrit sur champs, finalité, accès, rétention et qualification de donnée de santé | Services ; P1 |
| R55 | Contrats et responsabilités On-Prem : sauvegardes, matériel, réseau, mises à jour, perte de données, support | Juriste ; pharmacie ; APEX ; INPDP selon hébergement | Contrat signé, matrice RACI, procédure de sauvegarde/restauration et responsabilités explicites | On-Prem ; P0 |

## 3. Dossier CNAM prioritaire — rectification et chaîne d'avenants

La convention de base du 14/02/2019 prévoit à son article 92 une échéance au 31/01/2020 et une reconduction par avenant. La recherche du 30/11/2026 a retrouvé des références d'avenants postérieurs :

| Avenant | Date et acte d'approbation repérés | Publication repérée | État de la preuve / action |
|---|---|---|---|
| n°1 | conclu 06/04/2020 ; arrêté 22/05/2020 | JORT n°48 du 28/05/2020 | récupérer PDF officiel arabe, arrêté et annexe intégrale ; vérifier effet et clauses |
| n°2 | conclu 24/12/2020 ; arrêté 12/02/2021 | JORT n°17 du 16/02/2021 | PDF repéré via miroir ; récupérer version portail JORT et texte arabe |
| n°3 | signé 27/12/2021 ; arrêté 17/01/2022 | JORT n°9 du 21/01/2022 | notice retrouvée ; archiver JORT officiel et annexe arabe |
| n°4 | arrêté 12/09/2023 | JORT n°107 du 19/09/2023 | notice retrouvée ; archiver JORT officiel et annexe arabe |

**Sources de repérage consultées (les notices privées ne remplacent pas le JORT officiel) :**
- Convention de base 2019 : [PDF JORT n°34 du 26/04/2019](https://lake.jort.tn/journal-officiel/fr/2019/034.pdf) — source JORT ; le PDF français est une traduction pour information.
- Avenant n°1 : [notice JORT n°48 / arrêté du 22/05/2020](https://9anoun.tn/fr/kb/jorts/jort-2020-048-c99f2/arrete-du-ministre-des-affaires-sociales-du-22-mai-2020-portant-approbation-de-lavenant-ndeg-1-a-la-convention-sectorielle-des-pharmaciens-d-officine-de-detail-conclue-entre-la-cai-3a2eaddb8a4af295be2415f579f09586) — notice/texte retranscrit ; PDF arabe officiel et annexe à récupérer.
- Avenant n°2 : [notice JORT n°17 / arrêté du 12/02/2021](https://www.lois.tn/doc/48778) ; [copie PDF JORT n°17 via JurisiteTunisie](https://www.jurisitetunisie.com/download_jort.php?f=A2021_9990-F2021_017.pdf) — miroir documentaire, pas archive officielle directe.
- Avenant n°3 : [notice de l'avenant n°3 et JORT n°9 du 21/01/2022](https://www.lois.tn/doc/72974) — notice de repérage ; PDF JORT arabe et annexe à archiver.
- Avenant n°4 : [notice Diwan de l'arrêté du 12/09/2023](https://www.diwan.tn/fr/document/card/73095a13-b25e-41dc-9ad5-afdc576d6b32) et [référence JORT n°107 via Juridoc](https://www.juridoc.tn/document/loi-n--2004-71-du-2-aout-2004-portant-institution-d-un-regime-d-assurance-maladie/3266) — notices de repérage ; PDF JORT arabe et annexe à archiver.
- Contexte opérationnel : [TAP, décision syndicale de ne pas renouveler pour 2026 (25/10/2025)](https://www.tap.info.tn/fr/Portail-Titres-de-l-actualit%C3%A9/19381228-le-syndicat-des) ; [TAP, suspension annoncée au 01/11/2026](https://www.tap.info.tn/fr/Portail-Titres-de-l-actualit%C3%A9/20749684-le-syndicat-des). Ces articles rapportent des positions syndicales, pas des actes CNAM.

Aucun PDF officiel direct des avenants 1, 3 et 4 n'a encore été archivé dans cette branche ; pour l'avenant 2, la copie disponible provient d'un miroir. La recherche effectuée n'a pas établi l'existence ou l'absence d'un avenant postérieur à 2023 : la vérification doit se faire auprès du JORT/CNAM/Ministère, pas par extrapolation depuis les résultats web.

**Demandes CNAM/ministère (à préparer, pas envoyer sans instruction) :**
1. transmettre la chaîne complète des avenants 1–4 et tout avenant/accord postérieur, avec dates de signature, approbation et entrée en vigueur ;
2. confirmer le texte consolidé actuellement applicable, les catégories de pharmacies conventionnées, les éventuelles renonciations individuelles et la situation au 30/11/2026 ;
3. fournir la notification/acte officiel encadrant la suspension opérationnelle annoncée au 01/11/2026, son champ et les dossiers en cours ;
4. fournir la procédure de remboursement assuré applicable depuis le 01/11/2026 (formulaire, pièces, délais, canal, preuve de dépôt et recours) ;
5. fournir l'avenant et le cahier des charges prévus par les articles 33–34 de la convention de base, ainsi que les spécifications d'échange et habilitations actuellement valides ;
6. fournir les référentiels officiels de prise en charge, VEIC, taux, plafonds, prix de référence et historique.

**Réserve d'interprétation :** l'existence des avenants 1–4 ne prouve pas automatiquement une reconduction de durée au sens de l'article 92 ; seuls les textes intégraux et leurs clauses peuvent le démontrer.

**Garde-fou :** la découverte d'avenants ne vaut ni validation de leur portée consolidée, ni preuve de conventionnement individuel, ni autorisation de réactiver le tiers payant. Option B inchangée ; R23–R33 ouverts.

## 4. Demandes institutionnelles à préparer

| Autorité / partie | Paquet de demande | Pièces précises à demander | Réception probante |
|---|---|---|---|
| INPDP | SaaS, santé, transferts, sous-traitance, paie, accès éditeur, suppression, agrégats | Formulaires applicables, textes d'application, interprétation écrite des articles 8/16/22, exigences et décision/avis PHARM'OS | Accusé officiel, numéro de dossier, décision/avis signé, annexes |
| Ministère Affaires sociales / CNAM | Convention et remboursement | Avenants 1–4 et ultérieurs, consolidation, actes suspension/reprise, procédure remboursement, cahier des charges télétransmission | JORT/actes signés et réponse sur papier/en-tête ou canal officiel authentifiable |
| DPM / Ministère Santé | Prescription, délivrance, retours, réglementés, services | Corpus JORT arabe, tableaux, circulaires, modèles, listes AMM/génériques, procédures de registre, avis par scénario | PDF officiel, référence et date d'effet, réponse formelle |
| CNOPT | Déontologie, supervision, délégations, services et titulaire/ADMIN | Code consolidé, avis sur R2–R7/R14–R19/R34–R37/R47–R48/R54 | Avis signé daté, champ et qualification des répondants |
| DGI / Ministère Finances | TVA, timbre, avoirs, facture, caisse, immobilisations | Textes consolidés, lois de finances, doctrine et réponses aux cas concrets R26/R38/R39/R44/R45/R49/R51 | Texte JORT et rescrit/prise de position écrite applicable |
| PCT | Prix et circulaires | Originaux des circulaires, listes, dates d'effet, champ humain/vétérinaire, historique | Document PCT authentifiable et empreinte |
| ANMPS | Génériques, AMM et classification | Répertoire à jour, version, date d'extraction, licence, méthode de retrait et historique | Fichier original, métadonnées et preuve de publication |
| OECT / expert-comptable | Comptabilité et fiscalité officinale | Avis écrit sur exports, immobilisations, avoirs, rétention, créances et journaux | Note signée, périmètre et réserves |
| Banque acquéreur / opérateur TPE | Remboursement carte | Contrat commerçant, guide remboursement/annulation, délais et frais | Contrat signé et version des conditions |
| Hébergeur / sous-traitants APEX | Données et sécurité | Contrats, lieux de traitement/sauvegarde, sous-traitants ultérieurs, support distant, réversibilité et destruction | Contrats signés, annexes techniques, liste des pays |
| Pharmacie pilote / titulaire | On-Prem et délégations réelles | Contrat, responsabilités matériel/réseau, sauvegardes, accès support, rôles et délégations | Contrat signé et décision titulaire datée |

## 5. VEF-01 à VEF-13 — registre de preuves externes

Le statut documentaire courant connu est **13/13 non obtenues**. Les descriptions détaillées des VEF doivent être reprises mot pour mot depuis leur registre maître avant d'affecter un intitulé métier ; le présent plan n'invente donc pas leur objet individuel.

| ID | État connu | Action | Critère de réception / clôture |
|---|---|---|---|
| VEF-01 | Non obtenue | Retrouver définition canonique dans le registre maître, lier à son point R/ARB/A-PRO et désigner autorité/partie émettrice | Définition source citée + pièce exacte + émetteur + date + empreinte + analyse de portée |
| VEF-02 | Non obtenue | Idem, sans inférer son objet depuis les numéros voisins | Idem |
| VEF-03 | Non obtenue | Idem | Idem |
| VEF-04 | Non obtenue | Idem | Idem |
| VEF-05 | Non obtenue | Idem | Idem |
| VEF-06 | Non obtenue | Idem | Idem |
| VEF-07 | Non obtenue | Idem | Idem |
| VEF-08 | Non obtenue | Idem | Idem |
| VEF-09 | Non obtenue | Idem | Idem |
| VEF-10 | Non obtenue | Idem | Idem |
| VEF-11 | Non obtenue | Idem | Idem |
| VEF-12 | Non obtenue | Idem | Idem |
| VEF-13 | Non obtenue | Idem | Idem |

**Action préalable obligatoire :** localiser la définition des VEF dans le document maître d'origine et enregistrer les treize descriptions exactes dans la prochaine version du registre. Ne pas traiter VEF-01 à VEF-13 comme un lot homogène si leurs objets/autorités diffèrent.

## 6. Modèle de fiche de réception pour chaque preuve

- ID R/VEF :
- Intitulé exact :
- Document / acte / contrat :
- Autorité ou partie émettrice :
- Référence, numéro, article/annexe :
- Date signature / publication / entrée en vigueur :
- Langue et statut de traduction :
- URL/source d'origine :
- Date de réception et canal :
- Nom/fonction du dépositaire interne :
- SHA-256 du fichier original :
- Contrôle d'authenticité effectué par :
- Champ d'application et exceptions :
- Textes antérieurs modifiés/abrogés :
- Dépendances et points R liés :
- Analyse de portée PHARM'OS :
- Décision PO requise (oui/non, objet précis) :
- Statut : non sollicité / sollicité / reçu non contrôlé / authentifié / analysé / accepté / insuffisant :
- Réserve résiduelle :

## 7. Ordre d'exécution recommandé

1. **Lot CNAM** : archiver les avenants 1–4 et obtenir confirmation 2026 (SRC-01 corrigée) ; ne pas activer le tiers payant.
2. **Lot INPDP/SaaS** : produire cartographie des données/flux et contrats, puis demander avis/formalités.
3. **Lot prescription et substances** : corpus JORT arabe, tableau par catégorie, retours et registres.
4. **Lot référentiels/fiscalité** : DPM/ANMPS/PCT et DGI/OECT, avec versions, empreintes et dates d'effet.
5. **Lot contrats et On-Prem** : banques, hébergeur, sous-traitants, pharmacies pilotes.
6. **Lot VEF** : récupérer les définitions canoniques avant toute relance ou clôture.

## 8. Suivi d'avancement

- Plan de collecte : créé sur branche candidate.
- R1–R55 : 55 lignes de collecte proposées ; aucun statut de registre modifié.
- VEF-01–VEF-13 : 13/13 non obtenues ; définitions canoniques à récupérer avant qualification individuelle.
- Courriers : aucun courrier envoyé ; aucune demande institutionnelle transmise.
- Autorisations/dépôts : aucun dépôt INPDP effectué ou présumé.
- CNAM : avenants 1–4 repérés ; textes primaires complets et situation 2026 à confirmer.
- Produit : aucun flux CNAM/mutuelle activé ; option B préservée.
