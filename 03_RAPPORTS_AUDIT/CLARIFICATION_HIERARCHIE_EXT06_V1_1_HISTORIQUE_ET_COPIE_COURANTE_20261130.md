# PHARM'OS — Clarification de la hiérarchie documentaire EXT06 : v1.1 historique et copie courante

**Date :** 30/11/2026  
**Périmètre :** distinction des deux fichiers EXT06 présents dans `02_EXTENSIONS/`, rapprochement avec la source d'archive v1.1.6 et les arbitrages PO de fin novembre.  
**Nature :** contrôle documentaire. Aucun statut D/R, aucune permission, aucun code ou schéma modifié.

## 1. Constat majeur : les deux fichiers ne sont pas deux éditions courantes équivalentes

Le dépôt contient deux fichiers distincts :

| Fichier | En-tête et contenu vérifiés | Rôle documentaire correct |
|---|---|---|
| `EXT06_CATALOGUE_GOUVERNANCE_FINANCE_v1.1.md` | Version 1.1 datée du 03/11/2026 ; 1 490 lignes ; statut « validée dans son principe, corrections ciblées intégrées — soumise à revue documentaire » ; registre historique D72–D86 avec D73/D75 retenues par la revue de conception du 03/11, mais les autres D encore proposées | **Version historique de conception**, utile pour retrouver les spécifications v1.1 et leurs hypothèses de novembre 3. Elle ne constitue pas l'état PO courant. |
| `EXT06_CATALOGUE_GOUVERNANCE_FINANCE (1).md` | En-tête version 1.0 (proposition), 03/11 ; 1 223 lignes ; §11.1 réconcilie la matrice PO v1.3.5 du 27/11 et la clarification TVA ; renvoie au dossier consolidé v1.2.1 et addenda | **Copie de consultation réconciliée**, qui contient des annotations PO postérieures mais dont le nom de fichier et le numéro de version ne reflètent pas une édition consolidée nouvelle. |
| Source archive `docs/EXT06_CATALOGUE_GOUVERNANCE_FINANCE_v1.1.6.md` | 215 399 octets ; 1 711 lignes ; SHA-256 `7322bae07aafacd006980d35ae1370f9c71e8659061330aeea36dcaf0be34b88` | **Baseline source historique** ; identifiée dans l'archive complète. Pas publiée comme fichier autonome dans le dépôt. |

**Correction de lecture :** les rapports antérieurs ont parfois désigné `EXT06_CATALOGUE_GOUVERNANCE_FINANCE_v1.1.md` comme « v1.1 courant ». C'est inexact si « courant » signifie aligné sur les décisions PO postérieures au 27/11. La copie de consultation réconciliée est le fichier `(1).md`, qui porte encore un en-tête v1.0 et n'est pas une v1.1.7 ou une nouvelle version maître. Les deux fichiers doivent rester distincts jusqu'à création contrôlée d'une version candidate correctement nommée.

## 2. Arbitrages postérieurs à appliquer, sans réécrire l'histoire

Les divergences du §11 historique de la v1.1 du 03/11 sont résolues par la matrice PO candidate v1.3.6 sur la branche et les addenda PO datés, pas par l'en-tête ou le statut de la source :

- D72 : Super Admin APEX permanent et immuable, base physiquement distincte par pharmacie.
- D73 : validation à distance encadrée, MFA, confirmation explicite, motif, empreinte, usage unique/expiration et audit ; R48 reste ouvert pour la preuve réglementaire.
- D74 : réintégration stock uniquement par permission individuelle explicitement octroyée ; aucun héritage automatique.
- D75 : jour calendaire par défaut ; option jour d'exploitation activée explicitement, documentée et versionnée.
- D76 : réservation logique distincte du stock physique.
- D77 : accueil selon rôle et permissions effectives.
- D78 : enregistrement simple du type d'opération, nom du client et date ; pas de dossier clinique ni mesures structurées non demandées.
- D79 : `analytics.margin.read` requis, y compris G25.
- D80 : pré-comptabilité à titre indicatif ; écritures validées immuables ; correction par contre-passation liée et nouvelle écriture.
- D81–D86 : appliquer la matrice PO candidate courante, notamment plan comptable indicatif sans validation préalable obligatoire d'un expert-comptable (D83), rapprochement bancaire confirmé humainement (D85), seuil de charges paramétrable (D86).

Les statuts et formulations de la source du 03/11 ne doivent pas être recopiés dans un document courant sans réconciliation. Aucun statut D1–D86 n'est changé par le présent rapport.

## 3. Couverture des blocs spécifiques de la source v1.1.6

L'addendum `EXT06_ADDENDUM_RECONCILIATION_SOURCE_V1_1_6_MATRICE_PO_V1_3_5_20261129.md` identifie les blocs de la source à préserver comme spécifications. La copie de consultation `(1).md` possède des compléments §§11.1–11.1.2, mais leur présence ne signifie pas que les sections détaillées de la source v1.1.6 sont toutes reprises dans le corps courant.

| Bloc source | Couverture observée dans la copie de consultation | Statut |
|---|---|---|
| W4-D / D73 — validation distante | Présent dans le complément §11.1.2 A ; vérifier le renvoi et conserver les garanties dans toute consolidation | Couverture par addendum interne, pas preuve d'implémentation |
| W13 — clôture mensuelle de pré-comptabilité | Présent sous forme de complément §11.1.2 B et workflow W13 dans le corps | Spécification uniquement ; R46 ouvert |
| W14 — exceptions comptables | Complément §11.1.2 C, règles EX1–EX11 et tables mentionnées | Spécification uniquement ; pas de création de tables |
| W15 — brouillons d'écritures | Complément §11.1.2 D et invariants M20 | Spécification uniquement ; aucune écriture réelle créée |
| CP1–CP13 — immutabilité, idempotence, atomicité | Complément §11.1.2 E ; certains détails ne sont pas tous dans le corps initial | Spécification ; ARB-01 et prérequis techniques restent ouverts |
| EX1–EX11 — exceptions comptables | Complément §11.1.2 F | Spécification ; R46 ouvert |
| MT1–MT11 — couche métriques | Complément §11.1.2 G ; le corps contient les définitions de base mais pas toute la granularité et les contrôles | Couverture détaillée par addendum ; R46 ouvert |
| G25 — rentabilité | Complément §11.1.2 H et section G25 ; D79 contrôle l'accès aux marges | Spécification ; aucun test exécuté |
| MO1–MO10 — compatibilité multi-officines | Complément §11.1.2 I | Compatibilité future uniquement ; une base physique isolée par pharmacie, aucune vue consolidée ni table d'organisation créée |
| S-ACC / S-EXC / S-MET / S-MOF / S-RNT | Complément §11.1.2 J et matrices du corps | Scénarios de test seulement ; aucun PASS revendiqué |

Les compléments sont actuellement répartis entre le fichier de consultation et l'addendum dédié. Il est donc plus exact de parler d'une **couverture par corps + addendum**, pas d'une réintégration exhaustive dans le corps d'EXT06.

## 4. Incohérence de version à corriger lors d'une consolidation ultérieure

La copie `(1).md` :
- porte encore « Version 1.0 (proposition) » alors qu'elle inclut des réconciliations datées du 27/11 ;
- cite la matrice PO v1.3.5 alors que la branche contient la candidate v1.3.6 et que `main` conserve v1.3.5 ;
- renvoie au dossier consolidé v1.2.1, avec addenda ;
- garde un nom de fichier avec suffixe `(1)`, qui n'est pas une désignation de version documentaire stable.

**Traitement recommandé :** ne pas renommer ou écraser ces fichiers maintenant. Créer ultérieurement une nouvelle copie candidate EXT06 clairement versionnée, avec :
1. un en-tête indiquant le statut « candidate de réconciliation documentaire — non maître » ;
2. une référence explicite à la matrice PO candidate v1.3.6 sur la branche et à la matrice v1.3.5 sur `main` ;
3. une table de provenance des blocs repris du fichier historique v1.1, de la source v1.1.6 et des addenda ;
4. les sections détaillées conservées ou des renvois explicites vers les addenda, sans copier les propositions périmées ;
5. un historique de version et une note claire : aucun GO technique, aucune implémentation, aucune validation réglementaire.

Cette création de candidate est une étape documentaire ultérieure, non une autorisation de fusion ni une modification de la source.

## 5. EXT02 — état de couverture après intégration sélective

La copie EXT02 courante fait 872 lignes. L'addendum de comparaison source v1.0.6 (947 lignes) documente les annotations PO QPF du 10/11 intégrées depuis le 29/11 :
- §7.7 : journée comptable distincte des sessions, sessions multiples, conditions bloquantes, traitement des écarts `A_REGULARISER`, traçabilité et limites QPF-19/HAR-37 ;
- §9.4 : niveaux et cycle de vie des alertes, prises en charge/clôtures, accès et questions non tranchées.

Les règles QPF identifiées ont été réintégrées sélectivement dans le corps courant. La différence de 75 lignes entre la source et la copie n'est pas une mesure de contenu manquant. **La comparaison exhaustive des 947 lignes n'est pas certifiée** ; QPF-19 et les décisions D17–D26 non arbitrées restent dans leur statut.

## 6. Réserves de gouvernance et réglementaires

- R42–R55 restent ouverts selon le registre courant ; R44, R46–R51 et R52–R55 ne sont pas fermés par les spécifications EXT06.
- VEF-01 à VEF-13 : 0/13 validations externes obtenues dans le dossier de suivi.
- ARB-01 : moteur de base de données non choisi ; toute proposition SQLite de la source v1.1.6 reste une hypothèse.
- Les séries de tests EXT06 restent des spécifications ; aucun test n'a été exécuté dans cette mission.
- Les tables, permissions, événements, règles de passation et métriques décrits ne sont pas réputés créés ou opérationnels.
- Aucune vue consolidée multi-officines, aucun accès éditeur élargi et aucun flux CNAM/mutuelle n'est autorisé par cette réconciliation.

## 7. Conclusion

La hiérarchie EXT06 est désormais explicitée : **source v1.1.6 archivée → version de conception historique v1.1 → copie de consultation réconciliée `(1).md) + addendum**. Aucun de ces fichiers n'est à lui seul un maître pleinement consolidé et aligné sur la matrice PO candidate v1.3.6. Une nouvelle candidate bien versionnée sera nécessaire avant toute consolidation, mais les décisions PO et les réserves réglementaires doivent rester prioritaires.

**Aucune décision, permission, règle technique, validation externe ou autorisation GO n'est créée ou modifiée par ce rapport.**
