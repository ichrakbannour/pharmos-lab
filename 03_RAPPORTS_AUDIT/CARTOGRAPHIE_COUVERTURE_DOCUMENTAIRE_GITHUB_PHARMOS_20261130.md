# PHARM'OS — Cartographie de couverture documentaire du dépôt GitHub

**Date du contrôle :** 30/11/2026  
**Dépôt :** `ichrakbannour/pharmos-lab`  
**Branche examinée :** `audit/remediation-documentaire-20261130`  
**Référence :** branche candidate de travail ; ce document ne valide aucun livrable métier ou technique.

## 1. Objet et méthode

Cette cartographie mesure la couverture documentaire du dépôt par rapport aux catégories nécessaires à une base de référence exploitable : conception, extensions, décisions PO, architecture, prompts et rapports d'exécution, sources originales et audits.

Contrôles effectués :
- lecture des README de premier niveau et de dossiers ;
- inventaire récursif des fichiers Markdown présents dans la branche ;
- consultation des documents de référence de conception, d'extensions et d'architecture ;
- comparaison avec l'archive source complète du 27/11/2026 déjà fournie dans la conversation ;
- distinction entre document publié, source retrouvée dans l'archive, synthèse dérivée et pièce encore manquante.

L'archive complète consultée est `PHARMOS_SOURCE_EXPORT_20261127(1).zip`, 47 582 269 octets, 1 917 entrées, SHA-256 :
`9efbd14b4449d11a08b8ddd87efb170496c3275800763a96b6959b6cdea4c3ef`.

## 2. État de couverture par domaine

| Domaine | État observé dans le dépôt | Écart principal | Priorité |
|---|---|---|---|
| 01 — Conception générale | Dossier consolidé v1.2.1, addenda et registre historique v1.2.13 présents | La source v1.2.16 du 23/11 est identifiée dans l'archive et son rapport de réconciliation existe, mais la source intégrale n'est pas publiée individuellement ; les addenda PO du 27–30/11 doivent rester prioritaires | P0 documentaire |
| 02 — Extensions | EXT02 à EXT06 et addenda de réconciliation publiés | Les sources originales les plus récentes ne sont pas toutes présentes individuellement ; plusieurs copies restent des propositions et les versions d'archive ne doivent pas être promues automatiquement | P0 documentaire |
| 03 — Audits et pilotage | Rapports, registre d'actions, tableaux de pilotage, preuves réglementaires et addenda CNAM publiés | Les preuves externes manquantes doivent rester distinguées des simples métadonnées et des sources secondaires | P0 documentaire |
| 04 — Décisions PO | Matrice D1–D86 v1.3.6 candidate et décisions datées présentes | La v1.3.6 est candidate sur cette branche ; la v1.3.5 reste la référence de `main` tant que le PO n'a pas approuvé la promotion | P0 gouvernance |
| 05 — Architecture | État documentaire, clarification D3 et recommandation d'architecture présents | Deux sources importantes identifiées dans l'archive mais non publiées individuellement : étude ARB-01 et dossier A-JUR-01 ; ARB-01 reste ouvert, PT-13 non exécuté, avis juridique non obtenu | P0 documentaire |
| 06 — Prompts Genspark | README seulement ; aucun prompt ni rapport d'exécution publié dans ce dossier | L'archive contient des rapports P66 à P88 (liste non continue) et un dossier support P78, mais aucun prompt autonome n'a été identifié dans l'inventaire de noms consulté | P1 documentaire |
| 07 — Sources originales | Miroir de 42 fichiers et manifeste d'intégrité ; manifeste complémentaire de l'archive complète | Le miroir de 42 fichiers n'est pas l'archive complète de 1 917 entrées ; ne pas le présenter comme export exhaustif du code ou des documents | P0 provenance |

## 3. Sources maîtresses retrouvées dans l'archive mais non publiées individuellement

Les trois pièces ci-dessous ont été vérifiées dans l'archive source complète. Leurs empreintes SHA-256 sont conservées ici pour permettre un contrôle ultérieur avant copie ou publication.

| Source | Taille | SHA-256 | État GitHub |
|---|---:|---|---|
| `docs/CONCEPTION_PHARMOS_v1.2.16.md` | 222 926 octets | `0649386a0481bfbb5dc4d23660fe03a155f464214f5a629288b8b011d1cdb2d9` | Source retrouvée ; rapport de réconciliation publié ; fichier intégral non publié individuellement |
| `docs/ETUDE_ARCHITECTURE_ARB01_PHARMOS_v1.0.md` | 18 590 octets | `670f7ecc268316f1f080fd3c89ece0c07ec6020824de010c085a4195e1f6d621` | Source retrouvée ; référencée dans le README Architecture ; fichier intégral non publié individuellement |
| `docs/A-JUR-01_QUESTIONS_JURIDIQUES_PHARMOS_v1.0.md` | 14 815 octets | `e46627851fcfd920a1e43c0420cd5c78d5effc2fd057b56cc9b5003f1d604312` | Source retrouvée ; référencée dans le README Architecture ; fichier intégral non publié individuellement |

**Règle de conservation :** ces pièces sont des sources d'archive, pas des décisions. Toute publication future doit conserver l'original, son chemin source, sa taille et son empreinte ; une copie normalisée ou une synthèse doit être identifiée comme telle. La conception v1.2.16 ne devient pas automatiquement la conception active : ses éléments doivent être réconciliés avec les décisions PO postérieures, notamment celles du 27–30/11.

## 4. Rapports d'exécution présents dans l'archive complète, non centralisés dans `06_PROMPTS_GENSPARK`

L'inventaire de l'archive identifie les rapports suivants :

| Fichier source | Taille (octets) |
|---|---:|
| P66_RAPPORT_EXECUTION.md | 6 435 |
| P69_RAPPORT_EXECUTION.md | 9 069 |
| P70_RAPPORT_EXECUTION.md | 11 286 |
| P71_RAPPORT_EXECUTION.md | 10 672 |
| P72_RAPPORT_EXECUTION.md | 41 782 |
| P73_RAPPORT_EXECUTION.md | 30 202 |
| P74_RAPPORT_EXECUTION.md | 43 588 |
| P75_RAPPORT_EXECUTION.md | 60 015 |
| P76_RAPPORT_EXECUTION.md | 49 862 |
| P77_RAPPORT_EXECUTION.md | 33 689 |
| P78_RAPPORT_EXECUTION.md | 23 535 |
| P79_RAPPORT_EXECUTION.md | 27 770 |
| P80_RAPPORT_EXECUTION.md | 9 839 |
| P81-DOC_RAPPORT_EXECUTION.md | 7 495 |
| P81_RAPPORT_EXECUTION.md | 13 232 |
| P82_RAPPORT_EXECUTION.md | 9 317 |
| P83_RAPPORT_EXECUTION.md | 7 382 |
| P84_RAPPORT_EXECUTION.md | 9 999 |
| P85_RAPPORT_EXECUTION.md | 5 503 |
| P86_RAPPORT_EXECUTION.md | 10 265 |
| P87_RAPPORT_EXECUTION.md | 8 500 |
| P88_RAPPORT_EXECUTION.md | 18 358 |
| P78_DOSSIER_SUPPORT_GENSPARK.md | 13 090 |

Les numéros manquants dans cette liste ne sont pas supposés absents du projet : ils ne figurent simplement pas dans le résultat ciblé de l'inventaire par nom de fichier. Aucun prompt Genspark ne doit être reconstitué de mémoire ou attribué à une mission sans source.

**Action recommandée :** établir un manifeste des rapports d'exécution et publier par lots les rapports utiles après contrôle de provenance, de cohérence avec les décisions PO actuelles et de présence éventuelle de données sensibles. Les rapports historiques ne doivent jamais être interprétés comme autorisations actuelles de relancer une mission, un test, une migration ou une opération DEMO.

## 5. Règles d'autorité à appliquer à tout le dépôt

1. Les décisions PO datées prévalent sur les propositions contenues dans les extensions et les recommandations techniques.
2. Sur cette branche, la matrice D1–D86 v1.3.6 est une candidate documentaire ; la matrice de `main` reste v1.3.5 tant qu'aucune promotion n'est autorisée.
3. Les sources d'archive sont des éléments de provenance, non des versions automatiquement actives.
4. Les rapports d'exécution historiques attestent uniquement ce qu'ils démontrent dans leur propre périmètre et à leur date.
5. Les tests spécifiés ne sont pas des tests exécutés ; les preuves attendues ne sont pas des preuves obtenues.
6. Aucun document de conception ou d'architecture ne vaut GO technique, réglementaire, migration, build, déploiement ou intervention DEMO.
7. Aucun flux CNAM/mutuelle n'est activé ; Option B reste la règle V1 ; R23–R33 restent ouverts.

## 6. Plan de fermeture des écarts

| Ordre | Action documentaire | Critère de clôture |
|---|---|---|
| 1 | Publier ou joindre les sources intégrales v1.2.16, étude ARB-01 et A-JUR-01, sans écraser les versions présentes | Original, SHA-256, chemin d'origine, statut historique/proposition et lien d'index vérifiés |
| 2 | Créer un manifeste des rapports P66–P88 et des livrables Genspark retrouvés | Chaque rapport relié à sa mission, sa date, son périmètre, ses preuves et ses réserves ; prompts seulement si source réelle |
| 3 | Réconcilier les copies EXT02–EXT06 avec les sources d'archive pertinentes | Matrice source/copie/écart/décision PO, sans promotion automatique |
| 4 | Réconcilier la conception v1.2.16 avec les décisions PO jusqu'au 30/11 | Écarts fermés ou explicitement ouverts, sans écraser l'historique |
| 5 | Finaliser la cartographie architecture / sécurité / droit | ARB-01 reste ouvert jusqu'à décision PO ; PT-13 et A-JUR-01 ne sont pas réputés réalisés |
| 6 | Contrôler l'intégrité de tous les index et liens après chaque lot | Zéro lien local cassé, références candidates clairement marquées |

## 7. Conclusion

Le dépôt présente une couverture solide des audits et de la réconciliation des décisions, mais il n'est pas encore une base documentaire totalement exhaustive. Les écarts les plus structurants ne sont pas des problèmes de mise en forme : ce sont la disponibilité individuelle de sources maîtresses, le chaînage des rapports d'exécution et la comparaison systématique des versions d'extensions avec leurs sources originales.

Cette cartographie ne modifie aucun statut D ou R, ne crée aucune décision PO, ne ferme aucun point réglementaire et n'autorise aucune opération technique. Elle sert de plan de travail pour poursuivre la centralisation et la réconciliation documentaire.


## 8. Complément de contrôle des sources d'architecture et des rapports d'exécution (30/11/2026)

- Les originaux ARB-01 et A-JUR-01 ont été extraits et relus ; tailles et empreintes exactes vérifiées. Le [rapprochement ARB-01 / A-JUR-01 / PT-13](../05_ARCHITECTURE/RAPPROCHEMENT_ARB01_AJUR01_PT13_ET_DECISIONS_PO_20261130.md) explicite leur portée, leur dépendance aux décisions PO et la distinction entre clôture documentaire de PT-13 et exécution technique.
- A-PRO-15 ne signifie pas que PT-13 est déjà exécuté ou clos : la clôture selon RÉF-4 reste une condition ; le registre indique qu'aucune mesure PT-13 ni aucun prototype n'existent à la date de référence.
- Le manifeste des rapports d'exécution consigne les tailles, dates et SHA-256 de P66, P69–P88 (liste non continue), P81-DOC et du dossier support P78.
- Le triage automatisé a identifié des éléments nécessitant une revue manuelle : chemins locaux, IP, références aux mots de passe/accès, variables d'environnement et jetons. P76 comporte une description d'empreintes courtes d'un jeton et d'une lecture de variable d'environnement ; P77/P78 portent sur l'identité Genspark et les accès. Aucun rapport n'est déclaré publiable sans revue manuelle ; les originaux restent dans l'archive, sans publication brute.
- Le rapport P76 n'est pas qualifié de fuite avérée : il est placé en quarantaine de revue renforcée avant toute copie publique.

## 9. Cartographie des traitements de données de santé — ajout du 30/11/2026

Deux livrables documentaires complètent désormais le domaine INPDP :
- [Cartographie documentaire des traitements de données de santé PHARM’OS](CARTOGRAPHIE_DOCUMENTAIRE_TRAITEMENTS_DONNEES_SANTE_PHARMOS_20261130.md) : catégories de données, modules M07/M17/M18, finalités, destinataires, stockage projeté, conservation, accès support, IA et lacunes de preuve. Le stockage R2 des scans, les régions SaaS, les sauvegardes et les accès distants restent non vérifiés.
- [Addendum correctif de la décision INPDP n°4/2018](ADDENDUM_DECISION_INPDP_N4_2018_DONNEES_SANTE_HEBERGEMENT_20261130.md) : texte arabe du recueil, pages imprimées 52–60 ; champ officinal explicite, autorisation préalable, sécurité dès la conception, étude d'impact, audit de sécurité, chargé de protection des données, hébergement tunisien qualifié/agréé, contrat approuvé, consentement, communications et transferts.

Le complément hébergement inclut également le contrôle de la page officielle Ressources de l'INPDP : aucun cahier des charges conjoint ni registre d'hébergeurs qualifiés n'y est listé comme ressource distincte. Cette observation ne prouve pas l'inexistence des pièces ou des agréments.

Aucun audit technique, formulaire, contact externe, choix d'architecture ou validation de conformité n'a été réalisé. La cartographie décrit uniquement la conception documentaire.
