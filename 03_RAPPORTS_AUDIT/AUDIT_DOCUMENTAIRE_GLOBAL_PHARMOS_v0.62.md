# Audit documentaire global PHARM'OS — v0.62

**Date : 29/11/2026**  
**Périmètre :** contrôle de cohérence interne de la conception publiée v1.2.1, de ses addenda PO v1.3.5 / INC-06 / sécurité et des index documentaires.  
**Nature :** audit documentaire uniquement. Aucun code, schéma, test, build, migration, service, DEMO ou environnement système modifié.

## 1. Références contrôlées

- [Conception PHARM'OS v1.2.1](../01_CONCEPTION/CONCEPTION_PHARMOS_v1.2.1.md), blob Git `ebed00edabf2fcabd07da3cce3e4af83c52c78f9`.
- [Addendum PO v1.3.5](../01_CONCEPTION/ADDENDUM_CONCEPTION_v1.2.1_MATRICE_PO_v1.3.5_20261127.md), blob `9fea4b2f6c3625b65e2f7f577e397934fa4295e6`.
- [Addendum INC-06 / option B](../01_CONCEPTION/ADDENDUM_CONCEPTION_v1.2.1_INC-06_OPTION_B_20261127.md), blob `64e15cdb3767a9b4e6dddbeff2960add191431db`.
- [Addendum sécurité et option B du 28/11](../01_CONCEPTION/ADDENDUM_CONCEPTION_V1_2_1_RECONCILIATION_SECURITE_ET_OPTION_B_20261128.md), blob `11033f3e460ea5ee545f1aaac4e55a452345da7b`.
- [Matrice PO D1–D86 v1.3.5](../04_DECISIONS_PO/MATRICE_DECISIONS_D1_D86_v1.3.5.md).
- [Manifeste des cinq livrables retrouvés](../01_CONCEPTION/MANIFESTE_RECUPERATION_LIVRABLES_V1_2_1_20261128.md).

## 2. Conclusion principale : la v1.2.1 reste une source historique, pas un référentiel courant autonome

L'en-tête de la conception v1.2.1 indique explicitement « soumise à validation humaine — non validée dans son ensemble ». L'addendum v1.3.5 confirme que la v1.2.1 reste historique et n'est pas promue comme conception active. L'addendum sécurité du 28/11 fournit une lecture corrigée de certains domaines, mais ne remplace pas le document maître et ne valide pas ses autres sections.

La hiérarchie correcte reste :
1. décisions PO et matrice v1.3.5 pour les statuts/arbitrages ;
2. clarifications PO datées, dont TVA et option B ;
3. addenda documentaires pour les corrections expressément couvertes ;
4. conception v1.2.1 et extensions pour le détail, sous réserve de leur statut ;
5. rapports d'audit comme constats, sans pouvoir modifier une décision PO.

**Conséquence :** ne pas présenter la conception v1.2.1 comme dossier complet à jour simplement parce que trois addenda sont publiés à côté.

## 3. Écarts résiduels identifiés dans la conception v1.2.1

| Emplacement | Formulation / état trouvé | Référence courante | Qualification |
|---|---|---|---|
| §3.1, principe P10 | « Aucune valeur réglementaire ou fiscale présumée » et aucun taux par défaut | Clarification PO TVA du 27/11 : champ sur chaque produit, prérempli opérationnellement à 7 %, modifiable par le titulaire, 0 % admis, historisation, taux figé sur vente | Formulation historique à lire avec la clarification TVA ; l'addendum sécurité/option B ne la corrige pas |
| §3.2, principe P19 | Les taux, durées, plafonds et autorisations restent « sans valeur par défaut » | Clarification TVA PO : exception explicite de préremplissage opérationnel à 7 % ; ce n'est pas une qualification fiscale universelle | Contradiction littérale non corrigée dans le corps du document |
| §11.4 / tableau D27–D40 | Le groupe D27–D40 est présenté comme un ensemble de décisions en attente de validation | D40 est ARBITRÉE dans la matrice v1.3.5 ; D37 l'est aussi ; D27–D36 et D38–D39 restent proposés | Statut collectif trop large et devenu faux |
| §18 — compteurs | Le corps conserve les anciens compteurs 16 / 63 / 5 / 2 | Matrice v1.3.5 : 20 arbitrées, 61 proposées, 3 à réexaminer, 2 caduques | Compteurs historiques obsolètes |
| §19.2 RG5 | « 70 décisions non arbitrées » | La matrice courante compte 61 proposées + 3 à réexaminer ; 20 arbitrées et 2 caduques | Risque formulé avec un décompte historique, non actualisé |
| §20.1 bis | Le journal v1.2.1 conserve 16 / 63 / 5 / 2 et 70 décisions | Matrice v1.3.5 et addendum du 27/11 | Historique acceptable comme journal, à ne pas reprendre comme statut courant |

Le présent audit ne modifie pas la conception v1.2.1 : les formulations sont conservées comme trace historique. Les décisions PO et addenda postérieurs prévalent.

## 4. Addenda : contrôles de cohérence

### 4.1 Addendum PO v1.3.5

Le compteur courant est correctement annoncé : 20 / 61 / 3 / 2. La liste des décisions arbitrées comprend D3, D6, D37, D40, D44 et D72–D86. L'addendum précise qu'aucun statut D1–D86 n'est modifié et que les décisions P81–P91 restent distinctes.

Une erreur typographique est présente dans la référence de la matrice au paragraphe « Référence PO courante » : parenthèse fermante excédentaire après le nom du fichier. C'est mineur et ne change pas la cible documentaire.

L'addendum nomme EXT06 v1.0 comme canonique. Cette désignation doit désormais être lue à la lumière du contrôle d'historique Git publié en v0.58 : la copie EXT06 réconciliée actuellement publiée est `EXT06_CATALOGUE_GOUVERNANCE_FINANCE (1).md`, tandis que `..._v1.1.md` est historique. Ne pas réinterpréter la phrase de l'addendum comme une instruction de rétablir la copie v1.0 ancienne.

### 4.2 Addendum INC-06 / option B

Il conserve la matrice v1.3.4 comme référence à la date de l'arbitrage du 27/11. C'est cohérent historiquement ; pour l'état et les compteurs courants, la v1.3.5 prévaut. L'addendum précise correctement que l'arbitrage ferme INC-06 au niveau du périmètre métier uniquement, sans validation réglementaire ni autorisation de mise en service.

### 4.3 Addendum sécurité du 28/11

Il corrige correctement la lecture obsolète du §9.3 et décrit des contrats de sécurité comme exigences à prouver, non comme preuves acquises. Il maintient ARB-01 ouvert, PR-0 STOCK NON VALIDÉ et la phase 2 SUSPENDUE. Il ne couvre toutefois pas la correction P10/P19 TVA, les compteurs du §18, ni les statuts du tableau D27–D40 : ces écarts doivent rester visibles jusqu'à une réconciliation globale ultérieure.

## 5. Livrables compagnons v1.2.1 : état exact

Le manifeste confirme que les cinq livrables ont été retrouvés dans l'archive et leurs SHA-256 vérifiés :
- journal des modifications ;
- rapport de validation croisée ;
- rapport d'audit de cohérence ;
- matrice de déploiement SaaS/On-Premises ;
- registre des points ouverts.

Ils ne sont pas publiés individuellement dans le dépôt au moment de ce contrôle. Leur récupération authentifiée ne permet pas de prétendre que leur contenu a été relu dans cette tranche, ni de les considérer comme des pièces courantes. La publication éventuelle doit conserver exactement les octets et les empreintes du manifeste ; elle ne vaut pas validation de leurs conclusions. Le registre v1.2.13 retrouvé dans l'archive est lui aussi historique, et son statut ARB-03 est dépassé par l'arbitrage INC-06 du 27/11.

## 6. Corrections d'index effectuées

- Le README de conception contenait une référence erronée « audit v0.55 » pointant en réalité vers le fichier v0.56. Elle a été corrigée en « audit v0.56 ».
- L'index des rapports répétait deux fois les entrées v0.59, v0.58, v0.57 et v0.56. Les doublons ont été retirés ; l'ordre récent est désormais v0.62, v0.61, v0.60, v0.59, v0.58, v0.57, v0.56.
- Les fichiers de conception, addenda, décisions et sources historiques n'ont pas été réécrits.

## 7. Tableau de clôture

| Sujet | État |
|---|---|
| Hiérarchie PO / addenda / conception historique | Clarifiée |
| TVA P10/P19 dans le corps v1.2.1 | Écart identifié ; clarification PO prévaut |
| Statut D27–D40 | Écart identifié ; D37/D40 arbitrées, autres statuts selon matrice |
| Compteurs §18 et risque RG5 | Obsolètes ; v1.3.5 prévaut |
| INC-06 option B | Réconcilié au niveau du périmètre métier |
| Contrats sécurité | Exigences documentées ; preuves applicatives non établies |
| Cinq livrables compagnons | Retrouvés et hashés ; publication individuelle toujours absente |
| PR-0 STOCK | NON VALIDÉ |
| Réalisation technique / DEMO / système | Aucune action |

## 8. Suite de mission

Poursuivre la réconciliation chapitre par chapitre de la conception maîtresse et des pièces compagnons. Avant toute promotion d'un dossier maître, il faudra établir une table exhaustive reliant chaque règle de conception à la décision PO applicable, à l'extension source, à son statut (arbitré/proposé/ouvert/caduque) et à la preuve requise. Les cinq livrables compagnons ne seront publiés qu'à partir des octets sources effectivement accessibles, sans reconstitution ni réécriture.

**Conclusion :** les addenda publiés améliorent la lecture de la conception v1.2.1 mais ne la rendent pas entièrement actuelle. Les compteurs, les statuts du groupe D27–D40 et les principes TVA P10/P19 doivent être explicitement réconciliés dans une future version documentaire contrôlée. La conception v1.2.1 demeure non validée dans son ensemble. Aucun GO technique n'en découle ; PR-0 STOCK reste **NON VALIDÉ**.
