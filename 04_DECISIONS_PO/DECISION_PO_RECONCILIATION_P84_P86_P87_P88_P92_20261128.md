# PHARM'OS — Décision PO de réconciliation documentaire P84 / P86 / P87 / P88 / P92

**Date :** 28/11/2026  
**Autorité :** Product Owner PHARM'OS  
**Base :** rapport consolidé de réconciliation documentaire du 28/11/2026 (lecture seule, 15:54Z–16:07Z), plan P92 v2, addendum P92, matrice P92, P86 et complément R0.  
**Statut :** décisions documentaires approuvées par le PO ; aucune autorisation de réalisation technique n'en découle.

---

## 1. Objet et règle d'autorité

Le PO approuve la ligne directrice de réconciliation exposée dans le rapport consolidé du 28/11/2026. Le présent document consigne les arbitrages nécessaires pour éviter que les collisions d'identifiants, les versions historiques et les contradictions de séquencement ne conduisent à une mauvaise exécution.

Les documents P84, P86, P87, P88 et P92 restent conservés sans réécriture rétroactive. Le présent addendum constitue la référence de décision la plus récente pour les seuls points qu'il tranche explicitement.

**Règle impérative :** une décision documentaire, une validation de plan ou une autorisation de préparation isolée ne vaut pas autorisation de modifier le code, d'exécuter des tests/builds, de créer une migration, d'intervenir sur DEMO ou sur les services, ni de réparer le système.

## 2. A2 — consignation de l'exception ponctuelle

Le PO confirme que l'opération A2 du 28/11/2026 était expressément autorisée et limitée aux éléments suivants :

1. les trois fichiers C1-a :
   - `work/export_code/PHARMOS_SOURCE_EXPORT_20261127.zip.v1_controle_git_defectueux`
   - `work/export_code/PHARMOS_SOURCE_EXPORT_20261127.zip.v2_libelle_inventaire`
   - `work/export_code/PHARMOS_SOURCE_EXPORT_20261127.zip.part_abandonne_faux_positif`
2. le répertoire `work/p12_old` (1 418 fichiers, 150 répertoires), en supprimant le lien symbolique `node_modules` lui-même sans suivre ni toucher sa cible.

Le rapport d'exécution constate un gain de 553 136 Ko d'espace libre. Les empreintes de l'archive source finale, le dépôt Git, les dépendances, la DEMO et les autres éléments contrôlés sont restés inchangés.

**Portée juridique et opérationnelle de la décision :**
- A2 est une exception ponctuelle, expressément autorisée par le PO, limitée aux seuls éléments ci-dessus.
- Cette exception ne modifie, n'abroge et ne remplace aucune disposition générale de P86 §8.2 / PRQ-8 / S-6.
- P86 demeure inchangé : aucun autre nettoyage, suppression, déplacement ou réparation n'est autorisé par cette décision.
- Les documents antérieurs à l'ordre A2, notamment le complément R0 du 28/11 au §7.2–7.3, décrivent correctement l'état des autorisations au moment de leur relevé ; ils ne sont pas réécrits rétroactivement.

## 3. Identifiants canoniques — réservation et précautions P87/P92

Les identifiants historiques sont conservés dans leurs documents d'origine. Pour toute nouvelle rédaction, matrice, rapport ou prompt :

| Domaine | Identifiant canonique à employer | Correspondance historique |
|---|---|---|
| Règles de réservation P84 §3.1 | `RSV-1` à `RSV-7` | RES-1 à RES-7 de P84 |
| Protection du passage en PERTE | `P87-RES-1` | RES-1 de P87, P88 et P92 |
| Suivi obligatoire par lot à la création/adoption | `P87-RES-2` | RES-2 de P87, P88 et P92 |
| Vocabulaire / préservation des documents historiques | `P87-RES-3`, `P87-RES-4` | RES-3 et RES-4 de P87 |
| Cas de test de la matrice P92 | `RES1-01…RES1-12`, `RES2-01…RES2-11` | Identifiants de test conservés sans renommage |

Aucune exigence n'est fusionnée. P84 RES-1 à RES-7 restent des règles métier de réservation ; elles ne désignent pas les précautions A/B de P87/P88/P92.

Le contenu de P87/P88 relatif aux précautions A et B est désormais réputé tranché par P92 et par le présent addendum. Les originaux restent des preuves historiques de l'état des décisions à leur date ; les renvois futurs doivent pointer vers P92 et le présent addendum, sans altérer leur texte.

## 4. Référentiel documentaire unique et numérotation P92

Le dépôt documentaire de référence reste **`ichrakbannour/pharmos-lab`**, branche `main`. Aucun second dépôt ni espace documentaire de travail n'est créé.

Les trois pièces P92 canoniques sont :

- [P92 — Plan unique de réalisation STOCK, révision v2](P92_PLAN_UNIQUE_REALISATION_STOCK_REVISION_v2.md)
- [P92 — Addendum de réconciliation technique STOCK](P92_ADDENDUM_RECONCILIATION_TECHNIQUE_STOCK.md)
- [P92 — Matrice de traçabilité RES-1 / RES-2](P92_MATRICE_TRACABILITE_RES1_RES2_STOCK.md)

Le nom `P92_PLAN_REALISATION_STOCK_v2` était un nom de recherche attendu, pas le nom réel du fichier. Le nom exact ci-dessus est celui à utiliser.

Le rapport « P92 palier 3 sélectif » présent dans l'environnement Genspark le 25/11 et les pièces P92 publiées sur GitHub le 27/11 sont deux ensembles documentaires distincts qui portent le même numéro. Pour lever l'ambiguïté :
- employer **P92-GS-PALIER3** pour le rapport Genspark du 25/11 ;
- employer **P92-STOCK-27NOV** pour l'addendum, le plan v2 et la matrice du 27/11 sur GitHub.

Le titre littéral « rapport R0 PHARMOS LAB » n'est pas retrouvé. Les références réelles sont le précontrôle R0 STOCK du 27/11 et le complément R0 restauration Git du 28/11. Ne pas inventer ni renommer un document absent.

## 5. Séquence STOCK et correction des portes PR-3b

La séquence documentaire cible est maintenue :

`R0 → R1 → R2 → R3 → R3b → R4a [gel de livraison] → R4b → R4c → R4d → R4e → R7a → R5 → PC-1 → R6 → G6 (décision PO distincte)`

### 5.1 R3b et séparation des preuves

Le critère actuel PR-3b ne peut pas exiger que des contrôles serveur soient déjà exécutés et verts avant les lots R4b et R4e qui fournissent précisément ces contrôles. Il est donc interprété comme suit :

- **PR-3b — validation de préparation et des composants d'interface :** vérifie les composants V1/V3, les parcours d'écran, les messages métier, les actions de correction, les clés et ressources linguistiques, ainsi que les tests unitaires/composants réellement exécutables à ce stade. Les contrats serveur peuvent être simulés pour les tests de composants, mais les résultats simulés ne prouvent jamais le comportement réel du serveur.
- **Contrôles serveur PERTE :** restent NON EXÉCUTÉS / NON VÉRIFIÉS jusqu'à R4b, qui doit démontrer le refus par défaut, le contrôle des droits, de la quantité et de la confirmation, l'absence de voie de contournement et l'impossibilité de sortir de PERTE.
- **Contrôle final DP2-R1 côté service :** reste NON EXÉCUTÉ / NON VÉRIFIÉ jusqu'à R4e.
- **Intégration de bout en bout :** n'est déclarée PASS qu'après les lots serveur correspondants et leurs tests réels. PR-3b ne peut ni anticiper ni remplacer PR-4b ou PR-4e.

Un scénario non exécutable à R3b est inscrit explicitement NON EXÉCUTÉ ou NON VÉRIFIÉ, avec sa porte future. Aucun statut PASS n'est inféré d'une revue documentaire, d'une simulation ou d'un test préparé.

### 5.2 Langues, RTL et mobile

À R3b, les contrôles statiques et de composants FR/EN/AR ainsi que la cohérence RTL peuvent être exécutés lorsqu'ils ne nécessitent pas la phase navigateur suspendue.

Les contrôles visuels/fonctionnels navigateur, notamment les validations mobiles, restent NON VÉRIFIÉS tant que la phase 2 / PC-1 n'est pas autorisée et que les prérequis de capacité ne sont pas satisfaits. Ils ne constituent pas une condition artificiellement déclarée verte de PR-3b. Ils doivent être reportés à la porte réellement capable de les exécuter et demeurer visibles dans les réserves.

Le contrôle mobile est réintégré explicitement aux critères de suivi par lot P87-RES-2 / RES2, en cohérence avec P88. Son absence dans la formulation du plan P92 v2 est corrigée par le présent addendum.

## 6. Gel R4a, propriété des fichiers et séparation R3b/R7a

Le gel R4a est un **gel de livraison/version et de référence** : il interdit notamment la construction ou la copie d'une version livrable depuis le dépôt pendant la fenêtre de gel, conformément à P86/A-T1. Il n'interdit pas les modifications de code expressément prévues par les lots ultérieurs P86/P92, mais ces modifications restent strictement bornées par leur lot, le manifeste et les conditions d'arrêt.

**Règle particulière impérative pour les fichiers R3b :**
- R3b doit livrer ses fichiers d'interface V1/V3 avant R4a ; ils sont intégrés dans M0 avant le début du gel.
- Après R4a, aucun fichier d'interface R3b ne peut être modifié dans le cours normal des lots. Si une correction de ces fichiers devient indispensable, arrêt au premier écart, signalement au PO et révision formelle du plan/manifeste avant toute reprise.
- R4b et R4e peuvent modifier les éléments serveur relevant de leurs périmètres respectifs ; R7a peut modifier uniquement les éléments d'interface et messages qui relèvent de son périmètre P85/P86. Ces lots ne peuvent pas utiliser cette latitude pour modifier les écrans, ressources ou points d'entrée appartenant à R3b.
- R7a ne modifie pas les messages, clés ni points d'entrée du parcours PERTE R3b. Les zones de traduction partagées doivent être séparées par clés/ensembles de messages ; tout chevauchement technique doit être identifié et attribué avant modification.
- R7a conserve son périmètre exclusif P85/P86 : aucun point d'entrée de passage en PERTE, aucun écran complet PERTE, aucun écran catalogue de suivi par lot. Ces fonctions relèvent de R3b.

Les fichiers réellement actifs, les propriétaires de chaque zone et les empreintes sont constatés au relevé R0/R1 ; ils ne sont pas présumés à partir de noms historiques. Aucune modification silencieuse ni construction/copie de version interdite pendant le gel n'est admise.
## 7. Substitution explicite de la lecture P86-8 et A-T3

Le parcours utilisateur complet PERTE V1/V3 prévu par P92/R3b remplace, pour la réalisation future, l'ancienne lecture restrictive de P86-8 qui excluait tout écran de passage en PERTE.

Cette substitution est une décision de périmètre : le parcours PERTE est porté par R3b, avant R4a, et non par une extension de R7a. Elle ne modifie pas rétroactivement le texte de P86 ni les autres décisions P86-1 à P86-13.

A-T3 conserve ses limites historiques et ses non-autorisations. Le parcours R3b est identifié comme un lot distinct, soumis aux prérequis P86/P85 et à une autorisation technique expresse avant toute modification de code. La présente décision documentaire ne vaut pas cette autorisation.

## 8. Confirmation PERTE côté serveur

Le mécanisme de confirmation devra être conçu et fixé en R1 avant réalisation. Le principe PO est arrêté :

- le serveur demeure l'autorité ;
- la confirmation doit être liée à l'opération concernée et à la quantité exacte affichée ;
- un simple booléen, indicateur ou quantité fourni par le client ne constitue pas, à lui seul, une preuve suffisante ;
- une confirmation absente, expirée, réutilisée, incohérente ou portant sur une autre quantité doit être refusée ;
- le serveur vérifie les droits de l'acteur et l'état courant avant la transition ;
- tant que le parcours complet et les contrôles serveur correspondants ne sont pas disponibles ensemble, le passage en PERTE est refusé ;
- PERTE demeure définitive et aucune transition sortante n'est ajoutée.

Le choix du mécanisme technique exact (par exemple contexte/jeton d'opération émis côté serveur) est à spécifier en R1. Le présent addendum ne prétend pas qu'un mécanisme a déjà été implémenté ou testé.

## 9. Autorisation R3b et limites d'exécution

Le PO approuve ici la réconciliation **documentaire** et la clarification du périmètre R3b. Cette approbation :
- confirme la place et le contenu métier attendu de R3b dans le plan ;
- ne transforme pas l'autorisation antérieure de préparation en copie locale isolée en autorisation de modifier le code ;
- ne lève aucun prérequis PR-0, PRQ, PRH ou condition d'arrêt P86/P85 ;
- n'autorise aucun test, build, benchmark, copie de version, changement de configuration, migration 0022, intervention DEMO, PM2/systemd/service, nettoyage, suppression, déplacement, réparation EXT4, G6 ou G7.

**R3b ne démarre pas en réalisation** tant que PR-0 n'est pas validé et que les conditions d'autorisation technique applicables ne sont pas explicitement satisfaites. La phase 2 reste SUSPENDUE ; PC-1 n'est pas exécuté ; la migration 0022 reste NON CRÉÉE.

## 10. Seuil TMPDIR — plafond opérationnel conservateur vérifié

La vérification des sources primaires confirme deux valeurs distinctes :
- **P86 §8.2 / PRQ-2** fixe le plafond documentaire de référence à **300 000 Ko** pour le TMPDIR dédié.
- **P88 §3 et P90-4 (dans le rapport P88)** rapportent un TMPDIR dédié avec un plafond opérationnel de **150 000 Ko** et un arrêt du watchdog si son occupation dépasse 150 000 Ko. P87 §5.2 rappelle que les seuils de P84 sont des planchers de capacité pouvant être renforcés, et P88 applique ici une limite plus stricte.

En conséquence :
- P86 reste inchangé à 300 000 Ko comme plafond de référence du plan ;
- pour tout précontrôle opérationnel ultérieur, le plafond conservateur **150 000 Ko** est retenu comme limite effective, jusqu'à décision PO contraire ;
- aucune hausse à 300 000 Ko n'est autorisée par le présent addendum ;
- le seuil de 150 000 Ko ne valide pas à lui seul un TMPDIR : son emplacement, ses permissions, sa persistance, son espace disponible et les autres prérequis PR-0 doivent encore être vérifiés ;
- cette clarification ne vaut ni validation du TMPDIR actuel ni franchissement de PR-0.

La différence entre le plafond de référence P86 et la limite opérationnelle plus stricte constatée dans P88 est donc documentée, et non une contradiction à effacer.

## 11. Numérotation PRQ, renvois et rapports historiques

Les collisions de numérotation PRQ sont levées par qualification systématique de la source :
- employer `PRQ-P86-1` à `PRQ-P86-8` pour les prérequis de P86 §8.2 (notamment DEMO et interdiction de nettoyage) ;
- employer `PRQ-RAPPORT-5-EXT4` et `PRQ-RAPPORT-8-DOCUMENTS` pour les numéros employés par le rapport de mission de réconciliation ;
- dans tout nouveau rapport, ne jamais écrire « PRQ-5 » ou « PRQ-8 » sans préciser le référentiel.

Les documents P87, P88 et P93 restent historiques. Leurs sections de reprise doivent être lues avec P92 et le présent addendum ; elles ne sont pas réécrites rétroactivement. Les futures synthèses et prompts doivent citer le séquencement révisé et signaler que l'ancien séquencement est périmé lorsqu'il omet R3b.

Le complément R0 du 28/11 est antérieur à A2 et à certains relevés ultérieurs. Il reste valide pour son périmètre et son horodatage. L'état post-A2 et le présent addendum constituent le complément de suivi ; aucune donnée historique n'est remplacée par une valeur plus récente sans horodatage.

## 12. État de clôture documentaire et points non levés

| Point | Décision / statut |
|---|---|
| CD-1 — consignation A2 | Consigné au §2 ; P86 non amendé |
| CD-2 — identifiants RES | Tranché au §3 |
| CD-3 — renvois P87/P88 vers P92 | Tranché au §3 ; originaux préservés |
| CD-4 — lieu de référence P92 | Tranché au §4 : GitHub `pharmos-lab` |
| CD-5 — nom exact du plan | Tranché au §4 |
| CD-6 — porte PR-3b | Tranché au §5 |
| CD-7 — gel et fichiers R3b/R7a | Tranché au §6 |
| CD-8 — contrôle mobile | Réintégré au §5.2, exécution reportée selon capacité |
| CD-9 — substitution P86-8 / A-T3 | Tranché au §7, sans extension implicite de R7a |
| CD-10 — confirmation serveur | Principe arrêté au §8 ; choix technique détaillé à fixer en R1 |
| CD-11 — autorisation R3b | Portée clarifiée au §9 ; aucune autorisation de code nouvelle |
| CD-12 — collisions PRQ | Tranché au §11 |
| CD-13 — P88/P93 historiques | Renvoi futur imposé au §11 ; originaux préservés |
| CD-14 — actualisation R0/A2 | Traçabilité au §2 et §11 ; les relevés historiques restent datés |
| CD-15 — seuil TMPDIR 150k/300k | Sources P86/P88 recoupées au §10 ; 150 000 Ko retenus comme plafond opérationnel conservateur ; conformité du TMPDIR réel toujours NON VALIDÉE |

**Toujours bloquants ou non vérifiés :**
- PR-0 : NON VALIDÉ ; ligne de base R0d non obtenue.
- TMPDIR dédié conforme : NON VALIDÉ.
- Baseline STOCK : NON EXÉCUTÉE.
- Phase 2 / navigateur / validations visuelles mobiles : SUSPENDUE / NON VÉRIFIÉES.
- EXT4 : non réparé ; aucune réparation autorisée.
- Migration pharmacie 0022 : NON CRÉÉE.
- O-5, O-6, O-9, O-10 : OUVERTS.
- V-3 : NON APPROUVÉ.
- C7b : NON VÉRIFIÉ.
- G6/G7 : aucune autorisation.

---

**Décision finale :** la réconciliation documentaire est approuvée selon les règles ci-dessus. Les originaux P84/P86/P87/P88/P92 restent préservés. Le présent addendum est la référence PO de réconciliation ; il ne constitue ni un GO PR-0 ni un ordre de réalisation technique.
