# PHARM'OS — Plan opérationnel de collecte et de contrôle des preuves réglementaires R1–R55 / VEF-01–VEF-13

**Date :** 30/11/2026  
**Dépôt :** `ichrakbannour/pharmos-lab`  
**Branche :** `audit/remediation-documentaire-20261130`  
**Version :** candidate v1.1 — intégration avenant CNAM n°7 et matrice de provenance VEF  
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

## 3. Dossier CNAM prioritaire — convention 2019, avenants publiés et avenant signé de 2026

La convention de base du 14/02/2019 prévoit à l'article 92 une échéance au 31/01/2020 et une reconduction par avenant. La recherche complémentaire a identifié une pièce déterminante : **l'avenant n°7 signé le 15/01/2026 par la CNAM et le SPOT**, publié sur le site professionnel du SPOT.

### 3.1 Chaîne des actes repérés

| Avenant | Date / acte repéré | Publication / source | Portée et réserve |
|---|---|---|---|
| n°1 | conclu 06/04/2020 ; arrêté d'approbation 22/05/2020 | JORT n°48 du 28/05/2020 ; [notice lois.tn](https://www.lois.tn/doc/72953) | arrêté repéré ; obtenir JORT arabe et annexe complète |
| n°2 | conclu 24/12/2020 ; arrêté 12/02/2021 | JORT n°17 du 16/02/2021 ; [notice lois.tn](https://www.lois.tn/doc/48778) | copie JORT via miroir ; récupérer portail officiel et texte arabe |
| n°3 | signé 27/12/2021 ; arrêté 17/01/2022 | JORT n°9 du 21/01/2022 ; [notice lois.tn](https://www.lois.tn/doc/72974) | texte/annexe arabe à archiver et vérifier |
| n°4 | arrêté 12/09/2023 | JORT n°107 du 19/09/2023 ; [notice lois.tn](https://www.lois.tn/doc/62524) | texte/annexe arabe à archiver et vérifier |
| n°5 et n°6 | non retrouvés dans les pièces examinées | aucune preuve primaire identifiée | ne pas supposer leur inexistence ; demander les actes et annexes |
| **n°7** | **signé le 15/01/2026** par la CNAM et le SPOT | [PDF signé hébergé par le SPOT](https://spot.tn/media/articles/Avenant%20N7-15-01-2026.pdf) ; [page SPOT du 16/01/2026](https://spot.tn/?id=1288&mayor=articles) | copie signée des deux parties ; aucune publication JORT/approbation ministérielle identifiée dans les sources consultées |

### 3.2 Portée vérifiée de l'avenant n°7

La copie signée consultée contient trois dispositions :
- **Article 1 — règlement des honoraires :** principe « premier déposé – premier payé », sous réserve d'une dérogation exceptionnelle accordée par le représentant des pharmaciens signataire.
- **Article 2 — harmonisation des traitements :** engagement CNAM d'harmoniser les délais de traitement et d'instruction des factures relatives aux demandes d'accord préalable, APCI et maladies ordinaires ; exclusion expresse de toute distinction de délai ou de traitement entre ces régimes.
- **Article 3 — prorogation :** la convention sectorielle du 14/02/2019 est prorogée pour une durée d'une année à compter du **15/01/2026**.

La pièce porte les signatures/cachets des deux parties sur la page 2. C'est une preuve contractuelle professionnelle importante, plus forte qu'une simple annonce de presse. Elle n'est toutefois pas un JORT ni une confirmation administrative de la chaîne complète. La date de fin qui résulte littéralement de l'article 3 est à confirmer par les parties ; ne pas extrapoler une continuité sans examiner les périodes antérieures, les avenants n°5 et n°6 et les conditions d'effet.

### 3.3 Situation opérationnelle rapportée au 30/11/2026 — distincte de la durée contractuelle

- Le SPOT a annoncé le 30/10/2026 la suspension du tiers payant à compter du 01/11/2026 ([TAP, 30/10/2026](https://www.tap.info.tn/fr/Portail-Titres-de-l-actualit%C3%A9/20749684-le-syndicat-des)).
- Le 05/11/2026, plusieurs médias ont rapporté une déclaration du ministre des Affaires sociales devant une commission parlementaire, selon laquelle le versement des sommes dues aux pharmacies serait suspendu jusqu'à la reprise du tiers payant ([Webdo, 05/11/2026](https://www.webdo.tn/fr/actualite/national/tiers-payant-le-gouvernement-bloque-a-son-tour-les-paiements-aux-pharmacies-privees/406688/)). Le CNOPT a demandé confirmation de ces propos selon les comptes rendus disponibles ; aucun acte écrit CNAM/Ministère n'est archivé ici.
- Le SPOT a rappelé le 06/11/2026 que les relations contractuelles reposent sur la convention 2019 et ses avenants ([communiqué rapporté par Mosaïque FM](https://www.mosaiquefm.net/fr/national-tunisie/1535971/spot-la-cnam-tenue-de-payer-les-pharmaciens-sous-14-jours)).

**Conclusion de preuve révisée :** un avenant signé le 15/01/2026 proroge la convention pour un an à compter de cette date, sous réserve de vérification de son effet juridique et de la chaîne complète. La suspension opérationnelle annoncée par le SPOT au 01/11/2026 et le gel des paiements rapporté le 05/11/2026 sont des événements distincts de l'expiration ou de la résiliation formelle de la convention. Au 30/11/2026, l'état opérationnel et contractuel détaillé reste à confirmer par écrit auprès de la CNAM, du ministère et du SPOT.

**Demandes CNAM/ministère/SPOT (à préparer, pas envoyer sans instruction) :**
1. fournir les avenants n°5 et n°6, les originaux signés et tous les actes d'approbation/publication ;
2. confirmer l'authenticité, la date d'effet et la portée de l'avenant n°7 du 15/01/2026, ainsi que la date d'échéance calculée ;
3. confirmer le statut contractuel et le statut d'adhésion de chaque pharmacie au 30/11/2026 ;
4. transmettre l'acte écrit relatif à la suspension du tiers payant du 01/11/2026, son champ, ses exceptions et la procédure de reprise ;
5. transmettre l'acte écrit relatif à la suspension des paiements rapportée le 05/11/2026, son auteur, son fondement, sa portée et ses voies de recours ;
6. fournir la procédure de remboursement assuré actuellement applicable (formulaire, pièces, délais, canal, accusé de dépôt et recours) ;
7. fournir le manuel de procédure tiers payant actualisé, le cahier des charges des échanges électroniques et les habilitations techniques actuellement valides ;
8. fournir les référentiels officiels de prise en charge, VEIC, taux, plafonds, prix de référence et historique.

**Garde-fou :** l'avenant n°7 ne réactive pas automatiquement le tiers payant après l'annonce de suspension du 01/11/2026. Option B inchangée ; CNAM/mutuelles hors V1 ; aucun flux activé ; R23–R33 restent ouverts.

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

Le registre de conception v1.2.13 fournit des rattachements thématiques partiels pour dix identifiants. Les définitions canoniques intégrales restent dans des fichiers `docs/ENREGISTREMENT_ARBITRAGES_...` absents du dépôt actuel. La matrice de provenance détaillée est publiée dans [MATRICE_PROVENANCE_VEF_01_13_20261130.md](MATRICE_PROVENANCE_VEF_01_13_20261130.md).

| ID | Rattachement thématique vérifiable dans le registre v1.2.13 | Rattachement R / suivi | État |
|---|---|---|---|
| VEF-01 | Traitement fiscal des modes de règlement, avances et corrections | R44 ; HAR-48 | Non obtenue ; définition canonique absente |
| VEF-02 | Portée comptable des exports et mention « Comptabilité à titre indicatif » | R46 ; D80 | Non obtenue ; définition canonique absente |
| VEF-03 | Objet individuel non retrouvé | À récupérer | Non obtenue |
| VEF-04 | Durée/règles de conservation des justificatifs, notamment rejets | R41 ; DSP-16.4/19/20/24 | Non obtenue |
| VEF-05 | Chèque/crédit, identification client et sorties de rejet (rattachement HAR-41) | HAR-41 ; R40 indirect | Non obtenue ; intitulé exact à récupérer |
| VEF-06 | Remboursement/annulation des paiements par carte | R40 | Non obtenue |
| VEF-07 | Clôture de la journée comptable et articulation corrections/annulations | R49 ; HAR-39 | Non obtenue |
| VEF-08 | Responsabilité du pharmacien ADMIN en cas de délégation financière | R37/R48 ; HAR-40 | Non obtenue |
| VEF-09 | Objet individuel non retrouvé | À récupérer | Non obtenue |
| VEF-10 | Écarts de caisse et droit du travail | R50 | Non obtenue |
| VEF-11 | Objet individuel non retrouvé | À récupérer | Non obtenue |
| VEF-12 | Jour comptable, dates et règles de clôture (distinct de VEF-07 à préciser) | R49 ; D75 ; MT1 ; AN9–AN13 | Non obtenue |
| VEF-13 | Traitement fiscal/comptable des avances/corrections et conservation des pièces associées | R41/R44 ; HAR-48 | Non obtenue |

**Limites :** ces libellés sont des paraphrases de renvois explicites du registre, pas les titres canoniques des validations. VEF-03/09/11 sont laissées volontairement sans objet supposé. VEF-01/13 et VEF-07/12 se recoupent mais ne sont pas fusionnées. Aucun statut VEF n'est changé.

**Action préalable :** récupérer les enregistrements sources exacts listés dans la matrice de provenance, puis remplacer les paraphrases par les descriptions canoniques sans interprétation.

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

1. **Lot CNAM** : archiver les avenants 1–4, contrôler l'avenant n°7 signé le 15/01/2026, récupérer les avenants n°5/6 et obtenir confirmation écrite du statut opérationnel 2026 ; ne pas activer le tiers payant.
2. **Lot INPDP/SaaS** : produire cartographie des données/flux et contrats, puis demander avis/formalités.
3. **Lot prescription et substances** : corpus JORT arabe, tableau par catégorie, retours et registres.
4. **Lot référentiels/fiscalité** : DPM/ANMPS/PCT et DGI/OECT, avec versions, empreintes et dates d'effet.
5. **Lot contrats et On-Prem** : banques, hébergeur, sous-traitants, pharmacies pilotes.
6. **Lot VEF** : exploiter les dix rattachements thématiques identifiés, mais récupérer les définitions canoniques et les objets de VEF-03/09/11 avant toute relance ou clôture.

## 8. Suivi d'avancement

- Plan de collecte : créé sur branche candidate.
- R1–R55 : 55 lignes de collecte proposées ; aucun statut de registre modifié.
- VEF-01–VEF-13 : 13/13 non obtenues ; 10 rattachements thématiques partiels identifiés, 3 objets (VEF-03/09/11) non retrouvés ; définitions canoniques intégrales à récupérer.
- Courriers : aucun courrier envoyé ; aucune demande institutionnelle transmise.
- Autorisations/dépôts : aucun dépôt INPDP effectué ou présumé.
- CNAM : avenants 1–4 repérés et avenant n°7 signé le 15/01/2026 retrouvé ; avenants 5/6 et preuve administrative de la portée/état opérationnel 2026 à obtenir.
- Produit : aucun flux CNAM/mutuelle activé ; option B préservée.


## 9. Rectification de provenance VEF — archive source complète récupérée

La recherche initiale dans le seul dépôt GitHub était incomplète. L'archive source complète `PHARMOS_SOURCE_EXPORT_20261127(1).zip` a été retrouvée dans la bibliothèque de fichiers et inspectée en lecture. Elle contient les trois enregistrements originaux FINANCE du 10/11/2026 qui définissent les VEF.

- Archive SHA-256 : `9efbd14b4449d11a08b8ddd87efb170496c3275800763a96b6959b6cdea4c3ef`.
- Enregistrement VEF-01 à VEF-12 : `ENREGISTREMENT_ARBITRAGES_FINANCE_QPF_2026-11-10.md`.
- Ajout VEF-13 : `ENREGISTREMENT_ARBITRAGES_FINANCE_QPF_11_17_2026-11-10.md`.
- Rattachements ultérieurs : `ENREGISTREMENT_ARBITRAGES_FINANCE_QPF_18_24_2026-11-10.md`.

**Rectification :** les VEF-03, VEF-09 et VEF-11 ne sont plus des objets inconnus. Leurs définitions canoniques sont maintenant récupérées et transcrites dans [MATRICE_PROVENANCE_VEF_01_13_20261130.md](MATRICE_PROVENANCE_VEF_01_13_20261130.md), candidate v1.1.

| VEF | Définition retrouvée | Statut |
|---|---|---|
| VEF-01 | Comptabilité tunisienne : règlements carte/chèque, frais bancaires, transfert caisse → banque, TVA | NON OBTENUE |
| VEF-02 | Conditions de présentation des états comme comptabilité réglementaire et mentions | NON OBTENUE |
| VEF-03 | Données de carte, titulaire (INPDP) | NON OBTENUE |
| VEF-04 | Conservation des justificatifs financiers | NON OBTENUE |
| VEF-05 | Chèques : rejet, représentation, recouvrement | NON OBTENUE |
| VEF-06 | Remboursement par carte | NON OBTENUE |
| VEF-07 | Clôture journalière, rattachement des opérations | NON OBTENUE |
| VEF-08 | Responsabilité du pharmacien ADMIN dans les délégations ; accès d'un comptable | NON OBTENUE |
| VEF-09 | Limites éventuelles sur espèces, retraits, dépôts (aucune règle connue ni affirmée dans la source) | NON OBTENUE |
| VEF-10 | Écarts de caisse et droit du travail | NON OBTENUE |
| VEF-11 | Obligations bancaires et justificatifs pour dépôts, virements, retraits, frais, statut « déclaré » et import de relevés | NON OBTENUE |
| VEF-12 | Clôture de caisse et journée comptable au regard de la comptabilité tunisienne ; conservation/protection des données financières | NON OBTENUE |
| VEF-13 | Avances, crédit, réservation avec avance, traitement comptable/fiscal/juridique, annulation/non-retrait, mentions client et corrections d'opérations clôturées | NON OBTENUE |

**État corrigé :** 13/13 définitions canoniques récupérées ; 0/13 validations externes obtenues. Les treize objets sont des validations externes de travail et aucune personne ou institution n'est désignée dans les enregistrements sources ; la désignation du responsable de saisine relève du PO. Aucun statut R n'est fermé. Les anciennes phrases des sections 5 et 8 qui décrivaient VEF-03/09/11 comme inconnues ou les définitions comme non récupérées sont des constats historiques de la première passe ; la présente section et la matrice v1.1 font foi pour la provenance documentaire courante.

### 9.1 Conséquence pour la collecte

La collecte n'est plus une demande de « retrouver ce que signifient les VEF ». Elle devient une préparation de treize dossiers de validation externe, avec les autorités candidates et preuves minimales décrites dans la matrice v1.1. Les pistes d'interlocuteurs restent à confirmer par le PO ; aucune saisine ni envoi n'est réalisé par cette mise à jour.
