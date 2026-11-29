# PHARM'OS — Audit documentaire global v0.49
**Date :** 29/11/2026  
**Périmètre :** addendum de réconciliation STOCK P92 / R0 / décision PO du 28/11/2026 ; actualisation du rapprochement global v0.48.  
**Statut :** audit documentaire en lecture seule ; aucune validation technique et aucune autorisation de réalisation.

## 1. Objet et règle de lecture

Le présent rapport complète l'audit global v0.48. Il ne le remplace pas pour les sujets D1–D86, R1–R55, PD, ARB et PT qu'il a rapprochés. En revanche, pour le périmètre STOCK, les pièces PO du 28/11/2026 et les trois documents P92 canoniques prévalent sur toute synthèse antérieure.

**Référentiel unique :** dépôt documentaire `ichrakbannour/pharmos-lab`, branche `main`. Aucun autre dépôt ni espace documentaire de travail n'est créé.

## 2. Vérification des pièces P92 canoniques

Les trois pièces annoncées dans la décision PO du 28/11 sont effectivement présentes dans `04_DECISIONS_PO/` :

1. `P92_PLAN_UNIQUE_REALISATION_STOCK_REVISION_v2.md` — plan révisé du plan P86 ; R3b est placé avant R4a.
2. `P92_ADDENDUM_RECONCILIATION_TECHNIQUE_STOCK.md` — règles PO de réconciliation RES-1/RES-2, limites d'autorisation et précisions de séquencement.
3. `P92_MATRICE_TRACABILITE_RES1_RES2_STOCK.md` — exigences, zones techniques, cas de test proposés et preuves attendues.

Le nom canonique du plan est bien `P92_PLAN_UNIQUE_REALISATION_STOCK_REVISION_v2.md`. Le nom de recherche `P92_PLAN_REALISATION_STOCK_v2` n'est pas le nom du fichier à rechercher ou à citer.

Ces documents sont des pièces de préparation et de gouvernance. Leur présence dans GitHub ne prouve ni réalisation, ni test exécuté, ni PASS.

## 3. Autorité de la décision PO du 28/11/2026

Le fichier `04_DECISIONS_PO/DECISION_PO_RECONCILIATION_P84_P86_P87_P88_P92_20261128.md` est la référence la plus récente pour les sujets qu'il tranche. Il confirme notamment :

- P92-STOCK-27NOV : plan v2, addendum et matrice de traçabilité publiés dans `pharmos-lab`.
- P92-GS-PALIER3 : désignation réservée au rapport Genspark du 25/11, distinct des pièces P92-STOCK-27NOV.
- Les documents P84/P86/P87/P88/P92 historiques restent préservés ; aucune réécriture rétroactive.
- Les identifiants de réservation P84 sont désormais désignés RSV-1 à RSV-7 dans les nouveaux documents.
- Les précautions P87/P88/P92 sont désignées P87-RES-1 et P87-RES-2 ; les identifiants des tests de la matrice P92 restent RES1-01…RES1-12 et RES2-01…RES2-11.
- Les observations P87-RES-3 et P87-RES-4 conservent leurs identifiants qualifiés.
- Les prérequis P86 sont désignés PRQ-P86-1 à PRQ-P86-8 afin d'éviter les collisions avec des numérotations de rapports.

Aucune exigence n'est fusionnée et les anciens identifiants restent inchangés dans leurs documents historiques.

## 4. Séquence STOCK et portes : interprétation PO courante

La séquence documentaire cible est :

`R0 → R1 → R2 → R3 → R3b → R4a [gel de livraison] → R4b → R4c → R4d → R4e → R7a → R5 → PC-1 → R6 → G6 (décision PO distincte)`

### 4.1 PR-3b ne remplace pas R4b/R4e

La décision PO §5 distingue expressément les preuves selon le lot :

| Contrôle | Porte responsable | Statut avant exécution réelle |
|---|---|---|
| Interfaces V1/V3, parcours d'écran, messages métier, correction, ressources FR/EN/AR et RTL ; tests unitaires/composants réellement exécutables à ce stade | PR-3b | À exécuter dans le lot autorisé ; aucun PASS anticipé |
| Refus serveur PERTE par défaut, droits, quantité, confirmation liée à l'opération, absence de contournement et absence de transition sortante depuis PERTE | R4b / PR-4b | NON EXÉCUTÉ / NON VÉRIFIÉ |
| Contrôle final DP2-R1 côté service catalogue | R4e / PR-4e | NON EXÉCUTÉ / NON VÉRIFIÉ |
| Tests intégrés réels des interfaces et contrôles serveur | Après réalisation des lots concernés | Aucun PASS par simulation ou revue documentaire |

Les contrats serveur peuvent être simulés pour tester les composants d'interface en PR-3b. Ces simulations ne démontrent jamais le comportement réel du serveur et ne remplacent pas R4b ou R4e.

### 4.2 Langues, RTL et mobile

Les contrôles statiques et de composants FR/EN/AR et RTL peuvent être exécutés à R3b lorsqu'ils ne nécessitent pas la phase navigateur suspendue.

Les validations visuelles/fonctionnelles navigateur, notamment mobiles, restent NON VÉRIFIÉES tant que la phase 2 / PC-1 n'est pas autorisée et que les prérequis de capacité ne sont pas satisfaits. Leur report doit rester explicite ; elles ne peuvent pas être déclarées vertes par anticipation.

### 4.3 Gel R4a et propriété des fichiers

R4a est un gel de livraison/version et de référence, non une interdiction générale de toute modification de source dans les lots ultérieurs expressément prévus.

Règles particulières :
- les fichiers d'interface R3b doivent être finalisés et intégrés à M0 avant le début du gel ;
- après R4a, aucune modification ordinaire des fichiers d'interface R3b ; tout correctif indispensable exige arrêt, information PO et révision formelle du plan/manifeste ;
- R4b et R4e restent limités à leurs périmètres serveur respectifs ;
- R7a reste limité à son périmètre P85/P86 et ne peut pas modifier les écrans, ressources ou points d'entrée PERTE/catalogue appartenant à R3b ;
- les zones de traduction partagées doivent être séparées et attribuées avant toute modification.

### 4.4 Confirmation PERTE

Le principe PO est arrêté, mais le mécanisme exact reste à concevoir en R1 :
- confirmation liée à l'opération et à la quantité exacte affichée ;
- un simple booléen, indicateur ou quantité fourni par le client n'est pas une preuve suffisante ;
- confirmation absente, expirée, réutilisée, incohérente ou portant sur une autre quantité : refus ;
- vérification serveur des droits et de l'état courant ;
- tant que parcours complet et contrôles serveur ne sont pas disponibles ensemble, passage en PERTE refusé ;
- PERTE reste définitive, sans transition sortante.

Aucun jeton ou mécanisme technique particulier n'est réputé choisi ou implémenté par le présent rapport.

## 5. R0 : état réel du précontrôle Genspark

Le complément R0 du 28/11 §7 rapporte un relevé de l'environnement Genspark d'origine `/home/user/webapp`, distinct du bac à sable ChatGPT. Au moment du relevé :

- dépôt main propre, HEAD `f59b1e9dcf7ba752ad6dd4b3ed8f0ca96a054954) ;
- Node v22.23.4, npm 10.9.9, dépendances racine présentes ;
- mémoire disponible en baisse de 582 488 à 548 696 kB ;
- disque libre 841 448 puis 841 444 Ko, sous le seuil de lancement P86 de 1 000 000 Ko ;
- `/tmp` tmpfs environ 1 Go, saturé à 100 %, et `TMPDIR` non défini ;
- DEMO `/health` HTTP 200 deux fois en lecture seule ;
- journaux PRQ-6 NON VÉRIFIÉS ;
- aucun test exécuté : baseline P82 §9.5 = 0 test exécuté.

Tableau des statuts R0 au moment du relevé :

| Prérequis | Statut rapporté |
|---|---|
| PRQ-P86-1 | PASS avec réserve documentaire |
| PRQ-P86-2 — TMPDIR dédié | FAIL |
| PRQ-P86-3 — mémoire | PASS ponctuel, marge faible et en baisse |
| PRQ-P86-4 — espace disque | FAIL |
| PRQ-P86-5 — santé DEMO | PASS ponctuel, deux réponses OK |
| PRQ-P86-6 — journaux | NON VÉRIFIÉ |
| PRQ-P86-7 — limites d'exécution | PASS selon le relevé |
| PRQ-P86-8 — absence de nettoyage/déplacement | PASS selon le relevé |

**Conclusion R0 : PR-0 NON FRANCHIE.** Les blocages identifiés sont notamment TMPDIR non conforme et espace disque sous le minimum de lancement. La santé DEMO ponctuellement OK et le runtime Node conforme ne compensent pas ces échecs. La baseline reste non exécutée.

## 6. A2 : exception ponctuelle et limites

La décision PO §2 consigne l'autorisation ponctuelle A2 du 28/11, limitée :
- aux trois fichiers C1-a listés dans la décision ;
- au répertoire `work/p12_old` (1 418 fichiers, 150 répertoires), avec suppression du lien symbolique `node_modules` lui-même sans suivre sa cible.

Le rapport d'exécution constate 553 136 Ko d'espace libre récupérés et indique que l'archive source finale, le dépôt Git, les dépendances, la DEMO et les autres éléments contrôlés sont restés inchangés.

**A2 n'est pas une autorisation générale de nettoyage.** P86 et PRQ-P86-8 restent applicables ; aucun autre nettoyage, déplacement, suppression ou réparation n'est autorisé par cette exception. Les valeurs R0 antérieures à A2 restent valides pour leur horodatage, mais ne prouvent pas la conformité actuelle de PRQ-P86-2/4. Aucun nouveau contrôle de capacité ne doit être inféré du seul gain annoncé.

## 7. TMPDIR : valeurs de référence et statut réel

La décision PO du 28/11 §10 distingue :
- P86 §8.2 / PRQ-P86-2 : plafond documentaire de référence de 300 000 Ko ;
- P88 et P90 : plafond opérationnel plus strict de 150 000 Ko.

Jusqu'à décision PO contraire, **150 000 Ko est le plafond opérationnel conservateur**. Il ne valide pas le TMPDIR réel : emplacement, permissions, persistance, capacité libre et autres prérequis restent à vérifier. Le TMPDIR conforme est donc toujours **NON VALIDÉ**.

## 8. État STOCK à préserver au 29/11/2026

La décision PO du 28/11 maintient :
- PR-0 : **NON VALIDÉ** ; ligne de base R0d non obtenue ;
- baseline STOCK : **NON EXÉCUTÉE** ;
- phase 2 / navigateur / validations visuelles mobiles : **SUSPENDUE / NON VÉRIFIÉES** ;
- migration pharmacie 0022 : **NON CRÉÉE** ;
- O-5, O-6, O-9, O-10 : **OUVERTS** ;
- V-3 : **NON APPROUVÉ** ;
- C7b : **NON VÉRIFIÉ** ;
- G6/G7 : aucune autorisation ;
- EXT4 : aucune réparation autorisée ni réalisée.

Le présent rapport ne déclenche aucun test, build, benchmark, copie de version, modification de configuration, intervention DEMO, service PM2/systemd, nettoyage, suppression, déplacement ou réparation système.

## 9. Réconciliation avec l'audit v0.48

L'audit v0.48 demeure valable pour le rapprochement documentaire global D1–D86 et les points historiques qu'il traite. Pour STOCK, il doit être lu avec les pièces plus récentes et plus précises suivantes :

1. décision PO de réconciliation P84/P86/P87/P88/P92 du 28/11/2026 ;
2. plan P92 révisé v2 ;
3. addendum P92 ;
4. matrice P92 RES-1/RES-2 ;
5. complément R0 restauration Git du 28/11/2026.

En cas d'écart de formulation sur les portes, identifiants, seuils ou autorisations STOCK, la décision PO du 28/11 prévaut pour son périmètre. Aucun contenu historique n'est réécrit rétroactivement.

## 10. Actions documentaires consolidées

1. Maintenir les trois pièces P92 comme références canoniques dans `04_DECISIONS_PO`.
2. Dans tout nouveau rapport ou prompt, employer les identifiants qualifiés RSV-*, P87-RES-* et PRQ-P86-* selon la décision PO.
3. Conserver les statuts PR-0, TMPDIR, baseline, phase 2, migration 0022, O-5/O-6/O-9/O-10, V-3, C7b et G6/G7 sans promotion par déduction.
4. Si un futur relevé R0 est autorisé, le dater, relever les valeurs réelles et démontrer chaque PRQ séparément ; ne pas assimiler le gain A2 à un PASS.
5. Conserver la séparation des preuves PR-3b / R4b / R4e et reporter les contrôles navigateur/mobile à la porte effectivement autorisée et capable de les exécuter.

---
**Fin de l'audit documentaire global v0.49.**
