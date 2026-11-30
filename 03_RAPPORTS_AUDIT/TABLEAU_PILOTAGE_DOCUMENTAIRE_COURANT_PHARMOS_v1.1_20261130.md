# PHARM'OS — Tableau de pilotage documentaire courant (candidate v1.1)

**Date de consolidation :** 30/11/2026  
**Dépôt de référence :** `ichrakbannour/pharmos-lab`, branche `main`  
**Sources de priorité :** décisions PO datées, matrice D1–D86 v1.3.5, addenda de réconciliation EXT02–EXT06 ; le registre R1–R55 v1.2.13 est historique.

## 1. Décision de pilotage

Ce tableau est la vue de travail unique pour éviter de suivre séparément des listes historiques qui ne comptent pas les mêmes objets.

**Il ne fusionne pas les identifiants** R, PD, ARB, PT, HAR, QPF et VEF : ils ont des natures, des règles de clôture et des autorités différentes. Il n'attribue aucun statut nouveau et ne clôt aucun point.

## 2. Vue synthétique des chantiers

| Famille | Périmètre | État de travail | Ce qui manque pour conclure |
|---|---|---|---|
| R — réglementaire | R1–R55 | 55 points historiques ouverts ; aucun n'est fermé par les documents postérieurs examinés | Réponses officielles/juridiques datées, rattachées à chaque point ; priorité aux points bloquants du lot concerné |
| PD — documentaire | PD-01 à PD-08 | 7 ouverts ; PD-03 partiellement traité | Validation formelle des extensions, sources juridiques, pièces contractuelles, schémas documentaires, maquettes et journal du projet |
| ARB — arbitrages | ARB-01 à ARB-14 | ARB-02 fermé (D3) ; ARB-01 ouvert ; ARB-03 historique supersédé par INC-06 / D6-D37-D44 option B ; les autres sujets restent à examiner selon la matrice et les décisions postérieures | Décisions PO uniquement lorsque la question est encore pertinente et non déjà arbitrée ; aucun D87+ sans arbitrage explicite |
| PT — prototypes | PT-01 à PT-13 ; PT-14 à PT-17 en compléments facultatifs proposés | PT-01 à PT-13 restent des spécifications sans preuve d'exécution dans cet audit ; PT-16 est défini comme scénario de concurrence du dernier lot FEFO, conditionné par A-PRO-17 ; aucun test exécuté | Autorisation technique distincte ; PT-13 reste le comparatif nécessaire à ARB-01 ; PT-16 ne devient obligatoire qu'après acceptation A-PRO-17 |
| HAR / QPF | Suivis transversaux postérieurs au registre | Plusieurs éléments traités ou partiellement traités documentairement ; QPF-19/QPF-24 et autres reliquats explicitement ouverts dans les addenda | Rapprochement des reliquats avec les sources PO datées ; « traité documentairement » ne signifie pas clos |
| VEF | VEF-01 à VEF-13 | NON OBTENUES selon les pièces de suivi courantes | Avis/confirmation de l'interlocuteur externe compétent, daté et sourcé |

## 3. Regroupement des R1–R55 par extension

| Groupe | Points | Domaine | État |
|---|---|---|---|
| EXT03 | R1–R22 | Données de santé, ordonnances, dispensation, retours, OCR, conservation, LLM | OUVERTS |
| EXT04 | R23–R33 | CNAM, justificatifs, conservation, facturation, couverture, données transmises, remboursement assuré, règles et comptabilité | OUVERTS |
| EXT05 | R34–R41 | Retour/remise en vente, réglementés, annulations, délégations, avoirs, avances et justificatifs | OUVERTS |
| EXT06 | R42–R51 | Référentiels, fiscalité/TVA, immobilisations, comptabilité, services, délégations, clôture, données et prix/marges | OUVERTS |
| Transversal | R52–R55 | Accès APEX aux données, suppression, données des services, responsabilités On-Prem | OUVERTS |

**Important :** les décisions métier ultérieures (D28, D29, D37, D40, D74, D75, D80, D83, option B, TVA, etc.) peuvent préciser une règle de conception sans fermer le point réglementaire correspondant. Une décision PO ne remplace pas un avis externe.

## 4. Points documentaires PD

| Point | Objet | État / suite |
|---|---|---|
| PD-01 | Validation formelle des extensions | OUVERT — décisions de validation par extension nécessaires |
| PD-02 | Journal du projet historique | OUVERT — mettre à jour à partir d'une source récupérée ; ne pas écraser l'archive |
| PD-03 | Dossier v1.1 et README | PARTIELLEMENT TRAITÉ — README actualisé, dossier historique conservé |
| PD-04 | Grilles d'arbitrage | OUVERT — matrice PO courante utilisée ; ne pas confondre cela avec la clôture du PD |
| PD-05 | Schéma détaillé par lot | OUVERT — livrable ultérieur, seulement après choix technique et autorisation |
| PD-06 | Sources juridiques | OUVERT — trois dossiers de sources : protection des données (loi 2004-63, décret 2007-3004, INPDP), prescription/dispensation (lois 73-55, 69-54, 2009-30, arrêté 2008, ANMPS 2024) et fiscalité/prix (FAQ TVA 6 %, loi finances 2026, prix PCT 2026/30) ; SaaS, corpus à jour, registres numériques et autres domaines à confirmer |
| PD-07 | Maquettes par format | OUVERT — livrable design ultérieur |
| PD-08 | Documents contractuels | OUVERT — rédaction juridique nécessaire |

## 5. Arbitrages et références historiques à traiter avec prudence

La concordance détaillée des ARB-04 à ARB-14 avec les décisions PO postérieures est publiée dans l'[addendum de concordance](CONCORDANCE_ARB04_ARB14_DECISIONS_PO_POSTERIEURES_20261130.md). Elle évite de remonter au PO les questions déjà couvertes et maintient ouvertes celles qui ne le sont que partiellement.

- **ARB-01** : choix du moteur non arbitré ; aucune option (A1/A2/A3 ou autre) n'est retenue. PT-13 et prototypes liés requis avant arbitrage.
- **ARB-02** : fermé par D3 ; une base physiquement distincte par pharmacie, sans imposer un serveur dédié ; ne rouvre pas le choix du moteur.
- **ARB-03** : entrée historique du registre v1.2.13 ; supersédée par INC-06 et l'arbitrage PO du 27/11 (D6/D37/D44, option B). Ne pas la recompter comme arbitrage encore à prendre.
- **ARB-04 à ARB-14** : propositions/questions du registre historique. À confronter aux décisions PO postérieures avant de demander un nouvel arbitrage ; notamment les sujets d'accès Super Admin, licence, accès distant, titulaire/ADMIN, code initial, services et ordre d'intégration.
- **PT-01 à PT-13** : descriptions de prototypes, pas preuves de fonctionnement ni résultats de tests. Leur exécution relève d'une autorisation technique distincte.

### Références hors du décompte R1–R55 — définitions retrouvées

Le registre R1–R55 ne compte pas `PT-16`, `PO-01` et `HAR-36` parmi ses 55 points. Le contrôle de l'archive source complète a toutefois retrouvé leurs définitions ; ils ne sont donc pas « sans définition » :

- **PT-16** : complément facultatif de prototype sur la concurrence de plusieurs postes vendant le dernier lot FEFO ; conditionné par l'acceptation écrite A-PRO-17. Aucun test exécuté.
- **PO-01** : question de gouvernance sur la liste exacte des décisions réservées au PO ; les cases des options de C1 sont vides, donc aucune décision ou délégation n'est acquise.
- **HAR-36** : reliquat de conception sur l'exclusion du stock reçu non affecté du vendable, sous DSP-15.5/D76 ; ouvert, sans arbitrage PO requis a priori.

Voir [l'addendum de réconciliation](ADDENDUM_RECONCILIATION_PT16_PO01_HAR36_20261130.md) et le [manifeste des sources d'archive](../07_SOURCES_ORIGINALES/MANIFESTE_COMPLEMENTS_ARCHIVE_SOURCE_EXPORT_20261127.md). Ces références restent distinctes du décompte R1–R55 et ne sont ni fermées ni reclassées.

## 6. Chantiers documentaires prioritaires — ordre de traitement

1. **Concordance ARB-04 à ARB-14** : publiée ; les couvertures partielles, sujets supersédés et questions réellement ouvertes sont distingués. Aucun arbitrage PO nouveau demandé.
2. **Traçabilité R1–R55** : publiée en quatre tranches et contrôlée ; 55/55 identifiants présents une fois, aucun manque/doublon. Les 55 points restent ouverts.
3. **Sources juridiques officielles** : trois dossiers publiés — protection des données, prescription/dispensation et fiscalité/prix. L'article 43 de la loi de finances 2018 confirme le relèvement général de 6 % à 7 % ; la FAQ 6 % est historique. Le 7 % PO est cohérent ; restent à qualifier les suspensions/exceptions par position tarifaire et à vérifier le Code TVA 2026. Reste aussi à valider SaaS/agents, les listes à jour et l'équivalence numérique des registres ; PD-06 reste ouvert.
4. **Consolidation des suivis HAR/QPF/VEF** : conserver les statuts historiques, isoler les reliquats non résolus et identifier les pièces sources manquantes.
5. **Validation formelle des extensions et contrats** : après réconciliation documentaire ; aucune approbation globale implicite.

## 7. Garde-fous inchangés

- **EXT04 / CNAM :** le JORT publie la convention sectorielle de 2019 ; la TAP rapporte une suspension opérationnelle annoncée par le SPOT au 01/11/2026. La situation juridique et les modalités de remboursement 2026 restent à confirmer. Option B maintenue : CNAM/mutuelles hors V1, aucun flux actif.


- **R44 — taux PO 7 % corroboré :** l'article 43 de la loi 2017-66 relève de 6 % à 7 % les taux concernés à compter du 01/01/2018 ; la FAQ affichant 6 % est historique. R44 reste ouvert pour les exceptions/suspensions et la validation par position tarifaire ; aucune modification du taux PO.

- Matrice PO v1.3.5 et clarifications PO datées prévalent sur les propositions historiques.
- Les conventions privées sont dans le modèle option B, mais aucune n'est active par défaut ; le périmètre opérationnel ne doit pas être extrapolé. CNAM/mutuelles en tiers payant restent hors V1.
- `finance.operations.correct` et `cash.accounting_day.close` sont des permissions proposées, non créées.
- ARB-01 / moteur de base non choisi ; aucun schéma SQL ou moteur n'est validé.
- Les suites de tests EXT02–EXT06 sont des spécifications non exécutées dans le cadre de cet audit.
- PR-0 STOCK reste **NON VALIDÉ** ; phase 2 **SUSPENDUE**.
- Aucune migration, aucun déploiement, aucune opération DEMO/PM2/systemd, aucun nettoyage ni réparation EXT4 n'est autorisé par ce tableau.

## 8. Critère de fin de l'audit documentaire global

L'audit documentaire global pourra être déclaré **terminé** lorsque :
1. chaque référence historique aura une source et un statut courant explicites, ou sera marquée non exploitable sans inventer de définition ;
2. chaque point R aura une source officielle attendue, un interlocuteur et une dépendance clairement tracés, ou une mention motivée d'absence de source ;
3. chaque proposition D/ARB sera distinguée d'une décision PO arbitrée ;
4. les incohérences inter-extensions et les permissions proposées/non créées seront recensées ;
5. le rapport final séparera clairement les livrables documentaires des validations techniques, réglementaires et contractuelles encore manquantes.

**Conclusion :** le travail restant est désormais concentré sur la concordance et la traçabilité, non sur la création de nouveaux dépôts ou la répétition d'audits généraux. Le présent tableau devient la vue de pilotage documentaire de référence, sans se substituer aux sources PO.


### Complément EXT05 — R34/R35/R37 (30/11/2026)

Addendum de sources publié : [retours de médicaments, supervision et délégation](ADDENDUM_SOURCES_RETours_MEDICAMENTS_SUPERVISION_R34_R35_R37_20261130.md). Les textes consultés établissent le principe de supervision pharmaceutique (loi 73-55 art. 13 ; code déontologie art. 12) et une mesure administrative de rappel/retrait en cas de danger grave (loi 92-117 art. 8), mais ne prouvent pas un droit général de réintégrer/remettre en vente un médicament rapporté par un patient. Le décret 2019-1013 abroge le décret 92-1206 ; il traite de l'exploitation des officines, pas du retour patient. **R34/R35/R37 restent ouverts** ; R38–R41 inchangés. Aucun statut ni GO technique modifié.


### Complément EXT05 — R38/R39/R41 (30/11/2026)

Addendum publié : [avoirs, TVA et conservation](ADDENDUM_SOURCES_AVOIRS_CONSERVATION_R38_R39_R41_20261130.md). Les sources fiscales confirment les obligations de facturation et la numérotation continue ; le ministère indique que l'obligation ancienne d'état des affaires annulées a été abrogée (LF 2014, art. 89). La loi 96-112, art. 25, prévoit au moins dix ans pour les pièces comptables qu'elle vise, sans fixer toutes les durées des journaux, données personnelles ou dossiers pharmaceutiques. R38/R41 partiellement documentés mais ouverts ; R39 ouvert. Aucun statut ni GO technique modifié.


Complément R35 : la DPM recense la loi 69-54, la loi 92-52 et les textes associés ; la loi 69-54 distingue les tableaux A/B/C et prévoit des règles de registre/prescription propres à certaines substances. La durée de trois ans de l'art. 81 ne s'étend pas à tous les registres. La procédure de retour, destruction et rectification reste à confirmer ; R35 reste ouvert. Voir l'addendum EXT05 R34/R35/R37.


Compléments EXT05 R40/R41 (30/11/2026) : la BCT décrit les acteurs de la monétique et les banques STB/QNB exigent un contrat d'affiliation TPE qui fixe les engagements/limites ; aucune règle générale d'interdiction de remboursement espèces ni de délai uniforme n'a été démontrée. R40 dépend du contrat de l'acquéreur réel et reste ouvert. La loi 96-112, art. 14–15, prévoit des conditions de preuve, identification, numérotation, datation et organisation des journaux auxiliaires informatisés ; la conformité des journaux PHARM'OS n'est pas établie. R41 reste ouvert. Voir l'addendum sources R38/R39/R41.


Complément R36 : addendum publié sur les registres de substances réglementées. Les textes consultés encadrent certaines inscriptions et prescriptions ; l'article 27 de la loi 73-55 concerne les préparations magistrales et ne doit pas être extrapolé à tous les registres réglementés. La DPM signale une plateforme de déclaration depuis septembre 2024, sans documentation publique de rectification trouvée. R36 reste ouvert ; aucune correction automatique ou intégration n'est validée.


### Complément R51 — veille PCT actualisée au 30/11/2026

Le jeu Idaraty associé à la circulaire PCT 2026/30 (306 lignes, juillet) n'est pas le dernier état : le SPOT répertorie les circulaires 47/2026 (30/10), 48/2026 (06/11) et 49/2026 (novembre). Les 47/48 portent des mises à jour de références/prix ; la 49 est un avis de retrait de lots. Les circulaires PCT 34/2026 et 36/2026 montrent respectivement un changement de code PCT et un périmètre vétérinaire distinct. Une grille consolidée complète, les originaux 47/48/49 et la hiérarchie officielle des mises à jour restent à obtenir. **R51 reste ouvert** ; aucun prix importé ou validé, aucun statut R modifié. Détails et sources dans le [dossier R44/R51](DOSSIER_SOURCES_FISCALITE_PRIX_R44_R51_20261130.md).


### Complément documentaire R42/R43/R45/R46 (30/11/2026)

Dossier publié : [sources référentiels, immobilisations et comptabilité](${dossier}). R42 : les sources ANMPS 2025 confirment des catégories et traçabilités spécifiques pour les dispositifs médicaux, mais pas une matrice complète de vente officinale/vigilance. R43 : AMM DPM 07/10/2026 et répertoire génériques ANMPS janvier 2024 sont distincts ; licence ATC/DDD non confirmée. R45 : seuil fiscal 500 TND confirmé par note DGI 2/2019, sans équivalence automatique avec une règle comptable d'expense ; NC 05 impose une analyse distincte. R46 : loi 96-112 et NC 01 précisent le chemin de révision et les exigences des journaux informatisés ; le schéma/export PHARM'OS n'est pas validé. **R42/R43/R45/R46 restent ouverts.**


### Complément documentaire R47/R48 (30/11/2026)

Dossier publié : [sources services pharmaceutiques et responsabilité du titulaire](${dossier}). R47 : injections/vaccinations encadrées par un arrêté du 15/07/2021, avec qualification/attestation pour les préparateurs et registre spécial coté/paraphé ; D78, journal générique de service, ne couvre pas à lui seul ces mentions. Les autres actes et services restent à confirmer. R48 : les textes distinguent titulaire, gérant/associé, pharmacien assistant et remplaçant ; une délégation logicielle ne transfère ni qualité professionnelle ni autorisation administrative. **R47/R48 restent ouverts** ; ARB-11 reste à instruire, aucune décision PO nouvelle n'est présumée.


### Complément documentaire R49 (30/11/2026)

Dossier publié : [sources annulations, journée d'exploitation et clôture R49](DOSSIER_SOURCES_ANNULATIONS_JOURNEE_EXPLOITATION_CLOTURE_R49_20261130.md). Les sources officielles du ministère confirment la date de l'opération sur facture et la numérotation continue ; l'article 18 du Code TVA prévoit une facture globale quotidienne pour certaines ventes de détail aux consommateurs. La loi 96-112 impose une chronologie comptable jour par jour. D75 reste une règle métier de période d'annulation et ne déplace pas la date fiscale. Le décret de caisse 2019-1126 vise la consommation sur place, non la vente officinale par assimilation. La LF 2026 étend la facturation électronique aux prestations de services ; la fiche Idaraty mise à jour le 09/11/2026 précise que l'obligation vise les prestataires ayant déclaré l'activité de services comme principale ou secondaire, avec exclusions limitées pour certains services accessoires et documents tenant lieu de facture, et une transition possible après dépôt de demande d'adhésion TTN. Il faut donc qualifier l'activité déclarée de chaque officine et ses services au cas par cas ; aucune exemption globale n'est présumée. **R49 reste OUVERT** ; VEF-07/VEF-12 non obtenues ; aucun arbitrage PO, statut R ou GO technique modifié. Voir le complément de doctrine dans le [dossier R49](DOSSIER_SOURCES_ANNULATIONS_JOURNEE_EXPLOITATION_CLOTURE_R49_20261130.md).


### Complément documentaire R50 (30/11/2026)

Dossier publié : [sources paie, données personnelles et agrégats multi-officines R50](DOSSIER_SOURCES_PAIE_DONNEES_PERSONNELLES_AGREGATS_MULTIOFFICINES_R50_20261130.md). La loi 2004-63, art. 16, prévoit une exception conditionnelle pour le traitement de la situation professionnelle du salarié effectué par l'employeur et nécessaire à l'organisation du travail ; elle ne permet pas de présumer que l'exception couvre l'éditeur sous-traitant ou le propriétaire bénéficiaire. Les art. 4–6 couvrent l'identification indirecte ; l'agrégation n'est pas automatiquement une anonymisation. La vue propriétaire future doit rester inactive tant que l'employeur, le bénéficiaire, les formalités INPDP, la réidentification et les transferts ne sont pas qualifiés. Le Code du travail, art. 143–144, encadre bulletin et livre de paie ; la durée applicable à chaque fichier doit être distinguée de la conservation des pièces comptables R46/R53. **R50 reste OUVERT** ; VEF-10 non obtenue ; D81 et MO1–MO10 restent des spécifications, aucune table ni vue multi-officines créée.


### Complément documentaire R52–R55 (30/11/2026)

Dossier publié : [sources accès éditeur, suppression, services et On-Prem R52–R55](DOSSIER_SOURCES_ACCES_EDITEUR_SUPPRESSION_SERVICES_ONPREM_R52_R55_20261130.md). Le guide INPDP destiné aux pharmaciens identifie le pharmacien comme responsable du traitement ; l'éditeur qui agit pour son compte doit être encadré comme sous-traitant. La loi 2004-63 impose une traçabilité a posteriori des accès, mais aucune durée universelle du journal plateforme n'a été établie. L'article 45 encadre la destruction et les durées spécifiques des ordonnanciers et pièces comptables doivent être préservées. Les services nominatifs peuvent révéler des données de santé selon leur nature. Le décret-loi 2023-17 a remplacé le régime antérieur 2004-5 ; son audit obligatoire vise certaines catégories d'acteurs et son applicabilité à PHARM'OS doit être qualifiée. **R52–R55 restent OUVERTS** ; aucune accréditation, formalité, durée, responsabilité contractuelle ou conformité n'est présumée ; aucune implémentation autorisée.


### Précision de conformité INPDP — article 22 et formulaires (30/11/2026)

Complément aux dossiers R50 et R52–R55 : l'article 22 de la loi 2004-63 impose d'examiner les conditions de nationalité tunisienne, de résidence en Tunisie et d'absence d'antécédents judiciaires pour les responsables, sous-traitants et agents ; l'article 16 relatif à certains traitements RH n'énumère pas l'article 22 parmi les dispositions écartées. Le formulaire INPDP santé précise qu'il doit être joint à la déclaration générale ; un formulaire distinct est prévu pour les transferts à l'étranger. Le texte de l'article 22 et les attestations des formulaires ne reprennent pas exactement les mêmes mentions (notamment la résidence) : avis INPDP requis. Cette précision ne constitue pas une déclaration ou autorisation obtenue. **R50 et R52–R55 restent OUVERTS**.


### Réconciliation de provenance PT-16 / PO-01 / HAR-36 (30/11/2026)

Dossier : [addendum de réconciliation PT-16, PO-01 et HAR-36](ADDENDUM_RECONCILIATION_PT16_PO01_HAR36_20261130.md). Le contrôle de l'archive source complète a permis de préciser le constat du 29/11 : PT-16 est défini au plan directeur §8.4 comme complément facultatif de concurrence sur le dernier lot FEFO, conditionné par A-PRO-17 ; PO-01 est défini dans L3/C1/C7 comme liste des décisions réservées au PO, mais toutes les cases de C1 sont vides ; HAR-36 est défini dans l'enregistrement DSP-15 du 10/11 comme reliquat de conception sur l'exclusion du stock reçu non affecté du vendable sous D76. **Les trois restent ouverts/conditionnels ; aucun statut R1–R55, aucun arbitrage et aucun GO ne changent.** Manifeste des sources : [compléments de l'archive complète](../07_SOURCES_ORIGINALES/MANIFESTE_COMPLEMENTS_ARCHIVE_SOURCE_EXPORT_20261127.md).


### Écart de baseline du dossier maître de conception (30/11/2026)

Addendum : [baseline v1.2.16 retrouvée dans l'archive source](ADDENDUM_BASELINE_CONCEPTION_V1_2_16_ARCHIVE_20261130.md). GitHub contient `01_CONCEPTION/CONCEPTION_PHARMOS_v1.2.1.md` ; l'archive complète vérifiée contient v1.2.16 (23/11/2026), qui remplace v1.2.15. La v1.2.16 corrige uniquement l'identification de v1.2.15, mais v1.2.15 comporte des harmonisations de novembre absentes de v1.2.1 (DSP-15, DSP-16, QPF-24, HAR-36, VEF-13). La copie v1.2.16 n'est pas encore présente dans GitHub. Son tableau des livrables cite lui-même les anciennes versions v1.2.1 de la matrice et du registre ; elle doit donc être combinée à la matrice courante v1.3.5, au registre v1.2.13 et aux clarifications postérieures. **Baseline de conception du dépôt : MIXTE / À RÉALIGNER DOCUMENTAIREMENT.** Conserver v1.2.1 comme historique ; ne pas écraser ni créer une v1.2.17 ; importer v1.2.16 comme nouveau fichier seulement lorsque le transfert exact sera possible. Aucun arbitrage PO ni changement technique.


### Précision légale complémentaire — articles 8, 16 et 22 de la loi 2004-63

L'article 8 prévoit que les demandes d'autorisation contiennent une déclaration selon laquelle les conditions de l'article 22 sont réunies ; l'article 16 écarte certains articles pour le traitement RH employeur (dont 7 et 8), mais n'énumère pas l'article 22. Le texte du ministère de la Justice (JORT n°61/2004, art. 8, 16, 22) impose donc de clarifier l'application des conditions de nationalité tunisienne, résidence et absence d'antécédents aux représentants, agents, sous-traitants et sous-traitants ultérieurs. Une interprétation INPDP écrite est requise ; aucune conformité individuelle n'est présumée.


### Baseline des sources maîtresses — archive complète vs dépôt (30/11/2026)

Voir l'[inventaire de baseline](ADDENDUM_BASELINE_SOURCES_MAITRES_ARCHIVE_VS_DEPOT_20261130.md). Il établit les versions d'archive et les copies du dépôt sans les fusionner : conception v1.2.16 et registre d'actions v1.3.11 absents du dépôt ; matrice courante v1.3.5 postérieure à la source v1.3.3 ; EXT02/EXT03/EXT05/EXT06 nécessitent un rapprochement section par section ; EXT04 du dépôt intègre l'option B postérieure ; R1–R55 v1.2.13 est une copie normalisée. Les versions et empreintes ne valent pas preuve d'identité sémantique. Aucun remplacement automatique ni aucun changement de statut.


## Réconciliation EXT03 / EXT06 — 30/11/2026

- Livrable : [réconciliation détaillée EXT03–EXT06](RECONCILIATION_DETAILLEE_EXT03_EXT06_BASELINE_VS_DEPOT_20261130.md).
- EXT03 : grands blocs présents dans la copie ; addendum du 29/11 rétablit les précisions D28/D29/D33/D34/D39 et conserve D36/D37/D40. D37 et D40 sont arbitrées ; les autres décisions concernées restent au statut de la matrice. L’en-tête « version 1.0 » demeure une anomalie documentaire à corriger seulement après concordance intégrale.
- EXT06 : grands blocs fonctionnels et scénarios S-* présents dans la copie ; matrice PO v1.3.5 prévaut sur les propositions historiques D72–D86, notamment D72/D74/D77/D78/D83. Les tests restent des spécifications non exécutées.
- Limite : la concordance ligne à ligne des sources d’archive (EXT03 v1.1, EXT06 v1.1.6) n’est pas certifiée par ce livrable ; les écarts de longueur ne sont pas assimilés à des omissions. Aucun statut R, D, ARB, PT, QPF ou VEF n’est modifié.


## Vérification de concordance EXT02 / EXT05 — 30/11/2026

- Livrable : [vérification de concordance EXT02–EXT05](VERIFICATION_CONCORDANCE_EXT02_EXT05_ARCHIVE_DEPOT_20261130.md).
- EXT02 : 13 sections principales présentes ; §7.7 (journée comptable/QPF) et §9.4 (alertes E/F/I) intégrés. QPF-19/QPF-24 et HAR-37 restent ouverts ; `cash.accounting_day.close` reste une permission proposée, non créée.
- EXT05 : 11 sections principales présentes ; §4.9.1–§4.9.5 intègre les compléments PO. D61/D66 caduques ; D74/D75 et décision PO du 20/11 prévalent. `finance.operations.correct` reste proposée, non créée.
- Compteurs actuels des copies : EXT02 872 lignes ; EXT05 864 lignes. Les compteurs 805/826 dans les rapports du 29/11 décrivent un état antérieur et restent historiques.
- La concordance structurelle et métier des écarts déjà identifiés est documentée ; aucune comparaison caractère par caractère n’est revendiquée. Aucun statut D/R/ARB/PT/QPF/HAR/VEF, aucun test ni GO technique modifié.


## Contrôle transversal des permissions EXT02 / EXT05 / EXT06 — 30/11/2026

- Livrable : [contrôle transversal des permissions](CONTROLE_TRANSVERSAL_PERMISSIONS_EXT02_EXT05_EXT06_20261130.md).
- Cohérence générale confirmée entre EXT02 §1.2, EXT05 §5.3 et EXT06 §4.1/GV2–GV13 : rôle, octroi individuel, délégation, conditions cumulatives, contrôle serveur et administrateur unique.
- D74 : `stock.return.decide` reste hors attribution par rôle et exige un octroi individuel explicite.
- Réserve documentaire : EXT05 §5.2 affiche une matrice par rôle pour des permissions de vente/retour encore proposées. Cette matrice ne doit pas être interprétée comme active ni importée dans `role_permissions`. Clarification éditoriale recommandée, sans modifier les droits.
- `finance.operations.correct`, `cash.accounting_day.close` et les codes finaux de correction/annulation restent non créés ou non arbitrés selon leurs dossiers. Aucun statut D/R/ARB/QPF/HAR/VEF modifié.


## 8. Contrôle des renvois conception / extensions (30/11/2026)

Le [contrôle des renvois conception / EXT02–EXT06](CONTROLE_RENVOIS_CONCEPTION_EXT02_EXT06_20261130.md) confirme que la lecture métier courante est cohérente lorsque les décisions PO, la matrice v1.3.5 et les addenda sont appliqués ensemble, mais relève des renvois et copies historiques susceptibles d'induire en erreur :

- EXT04 et EXT05 renvoient encore dans leurs en-têtes au dossier v1.1, alors que le README de conception identifie v1.2.1 comme dossier consolidé courant.
- EXT03 est publiée sous version 1.0, tandis que sa source v1.1 et son addendum de réconciliation doivent être consultés pour les évolutions documentaires.
- EXT06 conserve deux copies de générations différentes ; la copie `(1)` et l'addendum source v1.1.6/matrice PO v1.3.5 forment la lecture courante, l'ancienne v1.1 restant historique.
- Le §9.3 de v1.2.1 et les tableaux/workflows EXT04 contiennent des formulations historiques de tiers payant neutralisées par les addenda option B ; CNAM/mutuelles restent hors V1.
- La réserve sur EXT05 §5.2 (matrice indicative non arbitrée/non activée) demeure à neutraliser éditorialement ; aucune permission ne doit être créée sur cette base.

**Suivi documentaire DOC-XR-01 à DOC-XR-05 :** actions éditoriales identifiées, sans arbitrage PO nouveau. Aucun statut R/PD/ARB/PT/HAR/QPF/VEF modifié ; aucune validation technique ou autorisation de développement créée.


### Exécution DOC-XR — 30/11/2026

- **DOC-XR-01 : réalisé.** En-têtes EXT04/EXT05 alignés sur le dossier consolidé v1.2.1 ; références historiques v1.1 préservées.
- **DOC-XR-02 : réalisé.** README EXTENSIONS distingue la copie EXT06 courante `(1)` de l'ancienne v1.1 historique et renvoie à l'addendum source v1.1.6.
- **DOC-XR-03 : réalisé.** README EXTENSIONS signale la copie EXT03 v1.0, la source v1.1 et l'addendum de réconciliation.
- **DOC-XR-04 : partiel.** README CONCEPTION rappelle la hiérarchie et la priorité de l'addendum option B ; EXT04 §5.2 est balisé comme matrice historique non arbitrée/non activée. La ligne §9.3 historique du dossier v1.2.1 n'est pas réécrite ; l'addendum du 28/11 reste le correctif de lecture.
- **DOC-XR-05 : réalisé.** EXT05 §5.2 est balisé comme matrice indicative non arbitrée/non activée ; les coches n'attribuent aucun droit. La numérotation §5.2 est préservée pour maintenir les renvois internes.

Ces opérations sont éditoriales uniquement. Aucun rôle, permission, convention, statut D/R/PD/ARB/PT/HAR/QPF/VEF, test, schéma ou autorisation technique n'a été créé ou modifié.


**Contrôle des liens internes :** huit fichiers affectés par les corrections DOC-XR ont été vérifiés ; aucun lien interne cassé confirmé dans ce périmètre. Ce contrôle ciblé ne constitue pas un audit de tous les liens du dépôt.


## Réconciliation conception v1.2.16 — 30/11/2026

- Livrable : [réconciliation du dossier maître v1.2.16](RECONCILIATION_CONCEPTION_V1_2_16_ARCHIVE_DEPOT_20261130.md).
- Source v1.2.16 authentifiée dans l'archive du 27/11 (SHA-256 `0649386a…d1cdb2d9`, 1 800 lignes) ; copie GitHub courante v1.2.1 (blob `ebed00ed…c52c78f9`).
- La correction v1.2.16 par rapport à v1.2.15 est seulement documentaire (titre/pied de page). En revanche, la v1.2.15 contient les harmonisations PO v1.2.5–v1.2.15 : §6.10 autorisations, §9.3 ventes hors stock/réservations avec avance, §8.3/§9.5/§9.6 finance, QPF-11 à QPF-24 et arbitrage D40.
- Anomalie interne §18 : compteurs historiques 16/63 subsistent à côté de la mise à jour 17/62 ; 69 décisions non arbitrées selon la note v1.2.13. La matrice PO v1.3.5 et les décisions postérieures priment.
- **Décision d'audit :** aucune copie maître écrasée ; v1.2.16 non promue car antérieure aux décisions PO des 20–30/11 (gouvernance titulaire, TVA, option B tiers payant, stock P83–P91). Réconciliation ciblée requise. Aucun statut D/R/ARB/PT/QPF/HAR/VEF, test ou GO technique modifié.


### Croisement v1.2.16 avec les décisions PO postérieures — 30/11/2026

- Livrable : [croisement v1.2.16 / décisions PO](CROISEMENT_V1_2_16_DECISIONS_PO_POSTERIEURES_20261130.md).
- §6.10 doit être lu avec la décision PO du 20/11 : titulaire autorité locale, remplaçant sans pouvoir implicite, permissions distinctes d'exécution et de correction/annulation ; aucune validation transactionnelle systématique après octroi explicite.
- DSP-15.5 reste une règle métier ; HAR-36 est un reliquat de conception (stock reçu non affecté non vendable) et demeure ouvert.
- Matrice PO v1.3.5 : 20/61/3/2 ; elle prévaut sur les compteurs historiques 17/62/5/2 de la v1.2.16. Option B tiers payant et clarification TVA du 27/11 prévalent sur les formulations antérieures.
- QPF-19/QPF-24, HAR-37, R réglementaires et VEF-01 à VEF-13 restent sous leurs statuts courants ; les permissions financières proposées ne sont pas créées. Aucun test, migration ou GO technique.


### Registre d'actions v1.3.11 — réconciliation documentaire (30/11/2026)

- Livrable : [réconciliation du registre v1.3.11](RECONCILIATION_REGISTRE_ACTIONS_V1_3_11_ARCHIVE_DEPOT_20261130.md).
- Source archive v1.3.11 : 99 152 octets, 627 lignes, SHA-256 `3496fe348c205c6ccc652002e7236f6e71c9d9ad2049e65a41c8dfbc8ca10fbc` ; copie publiée suivie : v1.3.2, 496 lignes.
- Les annotations v1.3.3–v1.3.11 documentent des décisions/clarifications (A2, gouvernance P0, DSP/QPF, limites des validations externes), mais déclarent explicitement ne modifier aucun statut, ne cocher aucune action et ne créer aucune action.
- La v1.3.11 date du 11/11 et ne reflète pas les décisions PO postérieures des 20–28/11. Pas de remplacement ; le tableau de pilotage du 30/11 reste la vue courante. Aucun statut ni GO technique modifié.


### Référentiel commun GO P0 — contrôle d'identité (30/11/2026)

- Livrable : [vérification d'identité RÉF-1 à RÉF-10](VERIFICATION_IDENTITE_REFERENTIEL_COMMUN_GO_P0_4_LIVRABLES_20261130.md).
- Les quatre copies GitHub v1.3.2 (rapport, plan, registre et synthèse) contiennent un bloc RÉF-1 à RÉF-10 de 20 445 caractères, identique caractère par caractère.
- Aucun écart rédactionnel dans ce référentiel commun ; le GO P0 demeure non autorisé selon le texte commun. Ce contrôle ne constitue ni une validation des exigences ni une autorisation technique.


## Croisement gouvernance P0 / décisions PO — 30/11/2026

- Livrable : [croisement gouvernance P0, plan directeur et registre](CROISEMENT_GOUVERNANCE_P0_DECISIONS_PO_PLAN_REGISTRE_20261130.md).
- Clarification de lecture : **PO / propriétaire du projet**, **SUPERADMIN APEX** (rôle global de plateforme) et **ADMIN-PHARMACIEN TITULAIRE** (autorité locale) sont trois fonctions distinctes ; les annotations historiques « PO/SUPERADMIN » ne prouvent aucune délégation de l'autorité PO.
- A-PRO-20 reste à compléter par une attribution nominative des rôles P0 ; la qualification de Genspark comme exécutant documentaire ne lui confère aucune autorité d'approbation ou d'exécution technique.
- La décision PO du 20/11 prévaut pour le titulaire, le remplaçant et les permissions de correction/annulation ; les noms et découpages techniques restent ouverts. Le plan v1.3.2 du 04/11 est une baseline historique, le tableau du 30/11 reste le suivi courant.
- **GO P0 non autorisé** : aucune C-01 ni attribution A-PRO-20 n'est réputée satisfaite. Aucun statut D/R/ARB/PT/QPF/HAR/VEF, test, GO ou droit technique modifié.


## Dépendances des actions P0 / architecture — 30/11/2026

- Livrable : [croisement des dépendances P0, PT-13, ARB-01 et Lot 0](CROISEMENT_DEPENDANCES_ACTIONS_P0_ARCHITECTURE_LOTS_20261130.md).
- Chaîne vérifiée : A-PRO-01 / A-PRO-02 / A-PRO-20 → A-TEC-02 → prototypes et PT-13 → A-JUR-01 + rapport PT-13 → A-PRO-15 (ARB-01) → A-PRO-21 (architecture) → Lot 0.
- Point à clarifier avant clôture d'A-PRO-20 : répartition nominative et séparation des fonctions rédaction, approbation, relecture et contrôle qualité dans A-TEC-02 / C-04.
- A-PRO-24 (P2) n'est pas un prérequis d'ouverture P0 ; A-JUR-01 ne bloque pas P0 ni la clôture documentaire de PT-13, mais reste obligatoire avant ARB-01 ; PT-07 reste requis avant Lot 0, sans bloquer la clôture documentaire de PT-13.
- Aucune action n'est réputée exécutée ; GO P0 non autorisé ; aucun statut D/R/ARB/PT/QPF/HAR/VEF modifié.


## Réconciliation ARB-03 / INC-06 après décision PO du 27/11 — 30/11/2026

- Livrable : [addendum d'obsolescence des références ARB-03 / INC-06 dans les livrables v1.3.2](ADDENDUM_OBSOLESCENCE_ARB03_INC06_PLAN_REGISTRE_V1_3_2_20261130.md).
- La décision PO option B du 27/11 arbitre D6/D37/D44 et clôt INC-06 **côté périmètre** ; ARB-03 ne doit plus être compté comme arbitrage à prendre. Tiers payant CNAM/mutuelles exclu de la v1 ; aucune convention privée active par défaut ; activation CNAM future conditionnée à preuve officielle et validation PO distincte.
- Reliquat repéré : A-PRO-12 reste « Ouverte » dans le registre v1.3.2 malgré l'arbitrage du périmètre. À réconcilier dans une future version contrôlée du registre ; ne pas modifier rétroactivement v1.3.2.
- R23–R33, confirmations officielles et modalités de conventions/remboursement restent ouverts ; aucune clôture réglementaire ni activation CNAM.


## Incohérence interne matrice PO v1.3.5 — ARB-03 — 30/11/2026

- Livrable : [addendum de contrôle ARB-03 dans la matrice PO v1.3.5](ADDENDUM_INCOHERENCE_ARB03_CONTROLE_MATRICE_PO_V1_3_5_20261130.md).
- Le §8 quaterdecies clôt INC-06 côté arbitrage du périmètre, tandis que le §9.1 inclut encore ARB-03 dans « ARB-03 à ARB-14 : ouverts ». Le tableau courant classe déjà ARB-03 comme supersédé. Cette ligne de contrôle est un reliquat textuel à corriger en prochaine version contrôlée de la matrice.
- ARB-03 est à exclure des arbitrages restant à prendre ; D6/D37/D44 restent arbitrées ; R23–R33 restent ouverts pour les vérifications réglementaires et conventionnelles. Aucun statut ni décision D modifié.


## Compteur A-PRO-18 — 30/11/2026

- Livrable : [addendum compteur A-PRO-18](ADDENDUM_COMPTEUR_APRO18_DECISIONS_NON_ARBITREES_20261130.md).
- A-PRO-18 annonce encore 70 décisions non arbitrées dans le registre v1.3.2 ; la matrice v1.3.5 est à 20 arbitrées / 61 proposées / 3 à réexaminer / 2 caduques. Base active à examiner par lot : 64 (61 + 3) ; D61/D66 sont caduques et ne sont pas à re-arbitrer. Ce compteur n'est pas un blocage global de P0.
- Correction à intégrer dans une future version contrôlée du registre ; aucun statut D ni décision PO modifié.

- **Précision de provenance A-PRO-18 :** la source d'archive v1.3.11 annotait déjà 69 (après D40), tout en conservant la ligne d'action à 70 et le statut ouvert ; la matrice v1.3.5 après D6/D37/D44 ramène à 66 non arbitrées au sens large, dont 64 actives à examiner. La v1.3.11 n'est pas publiée dans le dépôt ; la v1.3.2 reste la copie GitHub historique.


## Hygiène de l'index documentaire — 30/11/2026

- README d'audit : retours à la ligne Markdown normalisés ; une ancienne entrée de contrôle des renvois retirée au profit de l'entrée mise à jour ; deux entrées du même addendum EXT05 regroupées en une seule référence couvrant R38–R41.
- Tableau de pilotage : retours à la ligne littéraux `\\n` convertis en vrais séparateurs Markdown ; les références répétées dans des sections différentes ont été conservées lorsqu'elles servent de renvoi contextuel.
- Contrôle après mise à jour : aucun `\\n` littéral restant dans les deux fichiers ; les liens des nouveaux rapports restent présents. Aucun statut métier ou technique modifié.


## Intégrité des liens — index et tableau — 30/11/2026

- Livrable : [vérification d'intégrité des liens](VERIFICATION_INTEGRITE_LIENS_INDEX_PILOTAGE_20261130.md).
- Contrôle sur l'arbre Git complet de `main` : README = 126 liens locaux, tableau = 27 ; **0 lien manquant** après décodage des chemins URL-encodés.
- Mise en forme du README et du tableau normalisée ; aucune modification métier, statut ou GO.


## Cartographie consolidée des actions PO — 30/11/2026

- Livrable : [cartographie A-PRO-01 à A-PRO-24](CARTOGRAPHIE_ACTIONS_PO_APRO01_APRO24_ETAT_COURANT_20261130.md).
- 23 actions A-PRO actives recensées (A-PRO-19 retirée). Les quatre conditions bloquantes d'ouverture P0 sont A-PRO-01, A-PRO-02, A-PRO-20 et A-TEC-02 ; les autres décisions dépendent des prototypes, de l'architecture ou des lots concernés.
- A-PRO-12 : arbitrage INC-06 du périmètre déjà rendu, reliquat de registre à réconcilier ; A-PRO-18 : compteur historique à corriger, arbitrages toujours à traiter par lot. Les couvertures partielles ARB-04 à ARB-14 ne sont pas déclarées closes.
- Aucun arbitrage, statut, GO ou droit technique modifié.

- **Recontrôle après ajout de rapports :** README 128 liens locaux, tableau 30, soit **158 liens vérifiés et 0 manquant** sur l'arbre Git complet de `main`. Les compteurs initiaux 126/27 du rapport ont été actualisés.


## Couverture de l'index des rapports — 30/11/2026

- Contrôle de l'arbre Git complet : **124 fichiers Markdown au total**, dont le README ; **123 rapports** hors README, **123 référencés**, aucun rapport non indexé.
- Contrôle des liens après les derniers ajouts : README 128 occurrences, tableau 30 occurrences, **158 liens vérifiés, 0 cible manquante**.
- Rapport de vérification mis à jour : [intégrité des liens et couverture de l'index](VERIFICATION_INTEGRITE_LIENS_INDEX_PILOTAGE_20261130.md).


## Clôture du premier cycle d'audit documentaire — 30/11/2026

- Bilan final : [clôture du premier cycle d'audit documentaire PHARM'OS](BILAN_CLOTURE_PREMIER_CYCLE_AUDIT_DOCUMENTAIRE_PHARMOS_20261130.md).
- Périmètre clos : premier cycle de consolidation documentaire sur le dépôt canonique `ichrakbannour/pharmos-lab`, branche `main` ; 123 rapports Markdown indexés, 158 liens contrôlés, 0 cible manquante ; dépendances P0/architecture/lots et reliquats A-PRO-12/A-PRO-18/ARB-03 documentés.
- Les sujets métier, juridiques et techniques listés dans ce bilan restent ouverts selon leurs statuts. **Cette clôture ne vaut ni GO P0, ni GO STOCK, ni validation d'architecture, ni Lot 0.** Aucun test, prototype, build, migration, déploiement ou service système n'a été exécuté.

- **Recontrôle final après indexation du bilan de clôture :** 125 fichiers Markdown dans `03_RAPPORTS_AUDIT/`, dont le README ; **124 rapports, 124 indexés** ; README 129 liens et tableau 31 liens, soit **160 liens vérifiés, 0 cible manquante**.

---

## Addendum de réconciliation documentaire — candidate v1.1 (30/11/2026)

Le présent addendum prévaut, pour l'état courant de la branche candidate, sur les mentions de suivi historique des sections « Réconciliation ARB-03 / INC-06 », « Incohérence interne matrice PO v1.3.5 » et « Compteur A-PRO-18 » ci-dessus. Ces sections décrivent les constats et anomalies tels qu'ils existaient avant la préparation des candidates ; elles ne doivent plus être interprétées comme l'état actuel des documents candidats.

### Références documentaires courantes sur la branche

- Registre d'actions candidat : `REGISTRE_ACTIONS_PHARMOS_v1.3.3.md`. A-PRO-12 est clôturée uniquement pour l'arbitrage du périmètre INC-06 / option B ; A-PRO-18 reste ouverte.
- Matrice PO candidate : `../04_DECISIONS_PO/MATRICE_DECISIONS_D1_D86_v1.3.6.md`. ARB-03 est exclu des arbitrages encore ouverts ; aucun statut D1–D86 ni compteur n'est modifié.
- Décompte courant de la matrice : 20 arbitrées, 61 proposées, 3 à réexaminer, 2 caduques ; 64 décisions actives (61 + 3) à examiner par lot. D61/D66 sont caduques et ne sont pas à ré-arbitrer.
- A-PRO-12 : l'arbitrage PO option B du 27/11/2026 clôt INC-06 côté périmètre uniquement. R23–R33 restent ouverts ; aucune validation réglementaire ou conventionnelle, aucun flux CNAM/mutuelle n'est activé ou autorisé.
- Cartographie actualisée des actions PO : [candidate v1.1](CARTOGRAPHIE_ACTIONS_PO_APRO01_APRO24_ETAT_COURANT_v1.1_20261130.md).

### Dépendances et état P0

Les quatre conditions bloquantes d'ouverture P0 demeurent A-PRO-01 (autorisation et périmètre), A-PRO-02 (scénario S1/S2/S3), A-PRO-20 (désignation nominative des rôles P0) et A-TEC-02 (protocoles approuvés avant toute exécution). A-TEC-02 reste bloquée tant que les rôles nécessaires ne sont pas désignés et que les protocoles ne sont pas approuvés.

A-PRO-05 conditionne les groupes de prototypes dépendant du moteur et devient condition d'ouverture sous S1 ; A-PRO-06 / ARB-08 concerne PT-07 et le critère local, pas la clôture documentaire de PT-13 ; A-JUR-01 est obligatoire avant ARB-01, mais ne bloque pas l'ouverture P0 ni la clôture documentaire de PT-13 avec réserve motivée. Les autres décisions restent liées à leurs prototypes, à la validation d'architecture ou aux lots concernés ; elles ne constituent pas un blocage global de P0.

**Statut : GO P0 NON AUTORISÉ ; GO STOCK NON AUTORISÉ ; aucun prototype, test, build, migration, déploiement, accès DEMO ou service système autorisé par cette réconciliation.** Aucun statut PO, D, R, ARB, PT, QPF, HAR ou VEF n'est modifié par le présent addendum.
