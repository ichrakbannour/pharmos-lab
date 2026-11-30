# PHARM'OS — Rapprochement ARB-01 / A-JUR-01 / PT-13 avec les décisions PO courantes

**Date :** 30/11/2026  
**Branche :** `audit/remediation-documentaire-20261130`  
**Nature :** analyse documentaire dérivée de sources d'archive ; aucune décision technique, juridique ou PO n'est créée.

## 1. Sources contrôlées et provenance

Les deux documents ci-dessous ont été retrouvés dans l'archive `PHARMOS_SOURCE_EXPORT_20261127(1).zip`, sous `PHARMOS_SOURCE_EXPORT_20261127/docs/`. Leur contenu a été extrait et relu ; tailles et empreintes SHA-256 calculées sur les octets originaux.

| Document source | Taille | SHA-256 | Conclusion de provenance |
|---|---:|---|---|
| `ETUDE_ARCHITECTURE_ARB01_PHARMOS_v1.0.md` | 18 590 octets | `670f7ecc268316f1f080fd3c89ece0c07ec6020824de010c085a4195e1f6d621` | Étude comparative P58 du 23/11/2026, statut explicitement ouvert |
| `A-JUR-01_QUESTIONS_JURIDIQUES_PHARMOS_v1.0.md` | 14 815 octets | `e46627851fcfd920a1e43c0420cd5c78d5effc2fd057b56cc9b5003f1d604312` | Dossier de questions pour un juriste, et non avis juridique |

Les fichiers originaux ne sont pas encore publiés individuellement dans le dépôt. La présente note est une synthèse dérivée et ne prétend pas les remplacer. Leur publication intégrale devra préserver leurs octets, leur chemin d'origine et les empreintes ci-dessus.

## 2. Ce que l'étude ARB-01 établit — et ce qu'elle ne décide pas

L'étude P58 décrit une photographie technique datée du 23/11/2026 (HEAD indiqué dans la source : `ed99992`) : Node.js 22, Hono, `node:sqlite` comme moteur par défaut, adaptateurs D1 et mémoire, interface React/Vite SaaS et interface On-Prem JavaScript, 21 migrations officine et 3 migrations de contrôle. Ce sont des constats historiques de la source, pas une nouvelle vérification du code au 30/11.

Elle compare cinq options :
- O1 : Node.js + SQLite fichier par pharmacie ;
- O2 : Cloudflare Workers + D1 (+ R2) ;
- O3 : PostgreSQL, une database par pharmacie ;
- O4 : architecture à ports/adaptateurs avec un moteur par mode ;
- O5 : SQLite géré compatible, option hypothétique non étudiée.

Les exigences stratégiques rappelées sont notamment : même base de code SaaS et On-Prem, isolation stricte, base physiquement distincte par pharmacie, sauvegarde/restauration indépendantes, portabilité et limitation de la dépendance fournisseur. L'étude rappelle explicitement que D2 impose le mode local sans dépendance à Cloudflare et que D3 impose une base physiquement distincte par pharmacie.

**Conclusion de l'étude :** ne pas arbitrer ARB-01 en l'état ; conserver l'architecture à ports/adaptateurs comme principe de réversibilité ; O4 n'est qu'une hypothèse de travail proposée, pas un choix PO. L'étude conditionne le choix final à l'avis A-JUR-01, à la clarification de D3 pour PostgreSQL, aux mesures PT-13 et aux candidats retenus par le PO. Elle précise qu'aucun moteur n'est validé.

## 3. Ce que le dossier A-JUR-01 contient réellement

Le dossier est un questionnaire préparatoire. Il demande notamment à un juriste de qualifier :
- les familles de données, notamment ventes et ordonnances ;
- les rôles responsable de traitement / sous-traitant selon SaaS et On-Prem ;
- le régime INPDP applicable (déclaration, autorisation, responsable du dépôt) ;
- les obligations d'hébergement et de localisation en Tunisie ;
- les transferts transfrontaliers et les sauvegardes ;
- les durées de conservation, l'export, la suppression et les incidents ;
- les contrats, responsabilités et accès de l'éditeur aux données.

La source précise elle-même que les textes et exigences listés n'avaient pas encore été vérifiés à la source dans le cadre du dossier initial et que les questions ne peuvent être tranchées par l'équipe technique.

**Statut source :** aucun juriste désigné et aucun avis obtenu au moment de la rédaction. A-JUR-01 demeure une demande de validation externe à instruire, pas une preuve juridique.

## 4. Réconciliation avec l'état PO courant au 30/11

La cartographie A-PRO courante de la branche et le registre candidat v1.3.3 précisent les dépendances suivantes :

| Identifiant | État courant | Condition ou effet |
|---|---|---|
| A-PRO-05 | Ouverte | Le PO doit fixer la liste des moteurs candidats ; elle conditionne G2/G3 et PT-13 |
| A-PRO-15 / ARB-01 | Bloquée | Requiert la clôture documentaire de PT-13 selon RÉF-4, l'avis A-JUR-01 portant sur R1/R10 et une décision écrite du PO |
| A-PRO-21 | Bloquée | Validation écrite de l'architecture après A-PRO-15, A-PRO-14, A-TEC-17 et A-SEC-01 |
| A-PRO-22 | Ouverte | Confirmer l'inscription de PT-13 dans le périmètre autorisé ; cette inscription peut être intégrée à l'autorisation A-PRO-01 |
| A-PRO-01 | Bloquante P0 | Autorisation écrite du propriétaire listant les prototypes autorisés, données fictives uniquement |
| A-TEC-02 | Bloquante avant exécution | Protocole approuvé avant chaque prototype, avec environnement, données, scénario, critères, preuves et relecteur |

### Clarification essentielle sur PT-13

Le registre candidat RÉF-4 distingue :
- la **clôture documentaire** de PT-13 : elle peut être prononcée lorsque les prérequis obligatoires et les 13 critères sont traités, mesurés ou explicitement déclarés « non mesuré / non renseigné » avec motif et conséquence ;
- l'**exécution technique** : elle nécessite une autorisation explicite, le cadrage, les moteurs candidats, les prototypes prérequis et un protocole approuvé ;
- l'**arbitrage ARB-01** : il reste interdit tant que l'avis A-JUR-01 manque, même si PT-13 est clos avec réserve juridique.

Le registre v1.3.3 précise aussi qu'aucune mesure PT-13 n'existe et qu'aucun prototype n'a été exécuté dans le périmètre qu'il décrit. Par conséquent, la mention « PT-13 clos selon RÉF-4 » dans A-PRO-15 est une condition à satisfaire, et non une affirmation que PT-13 est déjà clôturé. Aucun rapport de prototype ne doit être inventé ni déduit d'un plan ou d'une matrice de tests.

### Distinction entre préparation documentaire et exécution

La rédaction et la revue documentaire des protocoles, la spécification des jeux de données fictives, la constitution des dossiers de sources et l'analyse comparative sur pièces peuvent avancer dans les limites autorisées. Elles ne valent pas autorisation d'exécuter un prototype, de modifier le dépôt applicatif, de lancer un build, une migration, un test technique ou une opération DEMO.

## 5. Contrôle de cohérence et points restant ouverts

1. **D3** : l'arbitrage PO exige une base physiquement distincte par pharmacie, avec serveur partagé possible ; cela ne choisit pas SQLite, PostgreSQL ou D1.
2. **ARB-01** : reste ouvert ; aucune option O1–O5 n'est retenue.
3. **A-PRO-05** : liste des moteurs candidats non arrêtée.
4. **PT-13** : son statut documentaire doit être établi strictement selon RÉF-4 ; aucune mesure technique n'est attestée ici.
5. **A-JUR-01** : aucun avis externe obtenu ; les questions de R1/R10 restent à instruire.
6. **A-PRO-21** : aucune validation formelle de l'architecture ne peut être présumée.
7. **R1 et R10** : demeurent ouverts jusqu'à obtention et validation des preuves appropriées.

## 6. Pièce de sécurité documentaire : rapport P76 non centralisé

Le rapport `P76_RAPPORT_EXECUTION.md` (49 862 octets dans l'archive) contient une description d'opérations de comparaison d'empreintes liées à un jeton de shell et à un fichier d'environnement, ainsi que des références aux noms de variables et à des chemins locaux. Le contrôle automatisé a détecté des passages nécessitant une revue de confidentialité, même si la source affirme ne pas avoir affiché le jeton lui-même.

**Décision de publication documentaire :** ne pas copier P76 dans le dépôt partagé en l'état. Le conserver en quarantaine de revue, déterminer si les empreintes courtes, chemins, noms de variables ou détails d'exploitation doivent être supprimés, puis préparer une copie expurgée clairement identifiée, avec empreinte de la source originale et journal des suppressions. Ne pas supprimer ni altérer l'archive source.

Ce contrôle ne conclut pas qu'un secret a été divulgué ; il applique une règle de prudence avant publication dans un dépôt public.

## 7. Conclusion

Les sources d'archive confirment la logique de gouvernance actuelle : architecture réversible, choix moteur différé, prototype PT-13 soumis à des conditions formelles, avis juridique requis avant arbitrage ARB-01 et décision finale réservée au PO.

**Aucun statut D, R, ARB, PT ou A-PRO n'est modifié par cette note.** Aucun moteur n'est choisi ; aucun avis juridique n'est réputé obtenu ; aucun prototype n'est exécuté ; aucun GO technique, P0, STOCK, build, migration, déploiement ou intervention DEMO n'est autorisé.
