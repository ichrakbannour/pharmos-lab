# PHARM'OS — Audit documentaire global v0.52

**Date :** 29/11/2026  
**Périmètre :** contrôle ciblé des divergences entre conception/EXT02–EXT06 retrouvées dans l'archive du 27/11, fichiers actuellement publiés dans `pharmos-lab`, matrice PO v1.3.5 et clarification TVA du 27/11.  
**Statut :** analyse documentaire de concordance ; aucune validation réglementaire, aucun changement de décision PO et aucune autorisation technique.

## 1. Résultat majeur : la clarification TVA du 27/11 prévaut sur les anciens textes

La conception v1.2.16 et EXT06 v1.1.6 conservent la formulation historique « aucun taux par défaut ». La copie EXT06 v1.1 actuellement dans GitHub la conserve également (§1.2 et §4.5, notamment `tax_rates`).

La clarification PO `04_DECISIONS_PO/CLARIFICATION_PO_TVA_20261127.md` tranche ultérieurement et explicitement le point fonctionnel :
- le champ TVA existe dès l'origine sur la fiche de chaque produit ;
- valeur initiale préremplie : **7 %**, valeur opérationnelle par défaut, sans prétendre que tous les produits relèvent légalement de ce taux ;
- modification par produit réservée à l'**ADMIN-PHARMACIEN titulaire** ;
- **0 % est une valeur explicite valide**, distincte d'une donnée absente ;
- modifications historisées (période d'effet, auteur, source justificative lorsqu'elle existe) ;
- taux appliqué figé sur chaque ligne de vente, sans recalcul rétroactif ;
- aucun autre rôle ne peut modifier les taux.

Cette clarification ne crée pas D87 et ne clôt pas R44. La validation réglementaire/comptable des taux réellement applicables reste ouverte.

**Écart documentaire confirmé :** la clarification est présente comme décision PO séparée, mais le corps du fichier EXT06 v1.1 dans GitHub et les versions d'archive examinées n'ont pas encore intégré ce complément. La formulation historique « aucun taux par défaut » est donc dépassée pour la valeur initiale opérationnelle ; elle doit être annotée comme historique, sans effacer l'exigence de vérification fiscale des catégories.

**Point de cohérence à traiter dans une version contrôlée d'EXT06 :** articuler le préremplissage produit à 7 %, la catégorie fiscale et les taux historisés sans créer deux sources de vérité concurrentes. Le comportement doit rester celui de la clarification PO : valeur par produit, modifiable uniquement par le titulaire, 0 % distinct de NULL, historique et taux figé sur la vente.

## 2. EXT02 : un complément substantiel v1.0.6 manque dans GitHub

| Élément | Dépôt GitHub | Archive source |
|---|---|---|
| Fichier | `EXT02_RH_TEAM_MANAGEMENT.md` | `EXT02_RH_TEAM_MANAGEMENT_v1.0.6.md` |
| Version affichée | 1.0 (03/11) | 1.0.6 (10/11) |
| Lignes | 805 | 947 |
| Taille source | — | 94 301 octets |
| SHA-256 source | — | `f25e7e5a4af283b5e5ed89cc8dd24586ae3bb415124fb553487526adca0603c0` |

La v1.0.6 ne se limite pas à changer son en-tête : elle ajoute des blocs d'harmonisation métier du 10/11, notamment :
- distinction entre session de caisse et journée comptable ;
- clôture de la journée par un ADMIN autorisé, après contrôle des sessions ;
- blocage de la clôture définitive en présence de sessions ouvertes/suspendues/en comptage ou d'écarts non régularisés ;
- maintien de `A_REGULARISER` comme valeur de `ecart_statut`, et non de `statut` ;
- identification de la session bloquante, du collaborateur et du motif ;
- éléments de gouvernance PHARM'OS CONTROL & AUDIT : accès différenciés aux rapports, alertes et régularisations, avec réserves explicites sur les permissions et périmètres non définis.

Ces annotations et réserves sont absentes du fichier EXT02 v1.0 actuellement publié. Il s'agit d'une lacune documentaire significative. La v1.0.6 doit être comparée et réconciliée avec les décisions et extensions plus récentes avant publication ; ne pas la recopier aveuglément.

## 3. EXT03, EXT04, EXT05 et EXT06 : règles de non-substitution

### EXT03 — ordonnances

L'archive contient EXT03 v1.1 dans `docs/archives/AUDIT_EXT03_v1.1/`. Cette version est antérieure à l'arbitrage PO INC-06 du 27/11. Le fichier EXT03 actuellement dans GitHub, bien que nommé sans suffixe de version et encore étiqueté v1.0, comporte déjà des mises à jour explicites sur D37 (option B) et D40 (deux jours comptables, sans avance), avec renvoi à la matrice v1.3.5.

**Conséquence :** ne pas remplacer le fichier GitHub par EXT03 v1.1 d'archive sans réconciliation. La source d'archive peut contenir des compléments fonctionnels, mais ses passages pré-27/11 ne peuvent pas supplanter l'arbitrage option B ni les règles D40 de la matrice actuelle. Une comparaison complète du contenu fonctionnel reste nécessaire.

### EXT04 — CNAM et conventions

La copie d'archive EXT04 v1.0 est antérieure à l'arbitrage option B. Le fichier EXT04 GitHub comporte déjà la clarification PO du 27/11 : remboursement par l'assuré et conventions privées en v1, aucune convention active par défaut, CNAM/mutuelles hors v1, activation future conditionnée à une vérification officielle et à une validation PO distincte.

**Conséquence :** conserver la copie GitHub enrichie ; ne pas la remplacer par EXT04 v1.0 de l'archive.

### EXT05 — annulations, retours et délégations

L'archive contient EXT05 v1.0.7 (94 849 octets, SHA-256 `8463d88484ca3dd9787236bd27aacfe6aea06fbb05c55ffabc66fb2cce577e96`). Le dépôt conserve EXT05 v1.0, mais son en-tête a déjà propagé D61/D66 caducs et les arbitrages D74/D75. La v1.0.7 d'archive contient des annotations complémentaires de gouvernance/finance et de points résiduels du 10/11.

**Conséquence :** l'archive doit être comparée aux textes PO du dépôt ; les statuts de D74/D75 et D61/D66 de la matrice v1.3.5 prévalent. Les D59, D60, D62–D65 et D67–D71 restent proposées selon la matrice ; leur présence dans une extension n'est pas une approbation globale.

### EXT06 — catalogue, gouvernance et finance

L'archive contient EXT06 v1.1.6 (215 399 octets, SHA-256 `7322bae07aafacd006980d35ae1370f9c71e8659061330aeea36dcaf0be34b88`). GitHub conserve EXT06 v1.1 (168 056 octets).

La v1.1.6 comprend les blocs d'harmonisation finance du 10/11, les clarifications sur les journées comptables, les sessions, les permissions bancaires et les corrections. Toutefois, les anciennes formulations/propositions d'EXT06 ne peuvent pas prévaloir sur les arbitrages ultérieurs de la matrice v1.3.5 :
- D74 : autorisation individuelle explicite, non attribuée automatiquement par rôle ;
- D75 : jour calendaire par défaut ; option jour d'exploitation activée explicitement, documentée et versionnée ;
- D76 : réservation logique distincte du stock physique, aucun bucket `RESERVE` ;
- D83 : modèle de plan comptable standard utilisable dès l'installation, adaptable et historisé, sans validation préalable obligatoire d'un expert-comptable ;
- D84 : classification thérapeutique standard initiale, modifiable, distincte des données réglementaires officielles ;
- D85 : rapprochement bancaire proposé automatiquement, confirmation humaine obligatoire ;
- D86 : seuil de validation des dépenses configurable par l'administrateur.

**Conséquence :** EXT06 v1.1.6 est une source riche de compléments, mais ne doit pas être publiée comme version courante sans réconciliation ligne à ligne avec D72–D86, les clarifications TVA et les addenda PO postérieurs. Le texte historique « aucun taux par défaut » est notamment supplanté pour le préremplissage opérationnel par la clarification TVA du 27/11 ; R44 demeure ouvert.

## 4. Hiérarchie de référence appliquée

Pour résoudre les divergences, appliquer :
1. décisions PO explicites postérieures, notamment clarification TVA du 27/11 et arbitrage INC-06 / matrice D1–D86 v1.3.5 ;
2. addendum PO P84/P86/P87/P88/P92 du 28/11 pour son périmètre STOCK ;
3. versions d'extensions les plus récentes, après vérification de leur compatibilité avec les décisions PO postérieures ;
4. conception v1.2.16 et registres historiques, comme sources de conception et de traçabilité, non comme décisions plus récentes ;
5. rapports d'audit, qui signalent les écarts sans créer de décision.

Une version plus récente dans l'archive n'est pas automatiquement la source qui prévaut : la date, le périmètre et les décisions PO postérieures doivent être pris en compte.

## 5. Actions documentaires restantes

1. Réconcilier EXT02 v1.0.6 avec les décisions et le périmètre PHARM'OS CONTROL & AUDIT ; publier une copie source distincte seulement après contrôle octet par octet et sans écraser v1.0.
2. Comparer intégralement EXT03 v1.1 d'archive à EXT03 GitHub ; conserver les mises à jour PO D37/D40 et isoler les ajouts compatibles.
3. Réconcilier EXT05 v1.0.7 et EXT06 v1.1.6 avec la matrice PO v1.3.5 et les addenda ; ne pas réactiver de propositions.
4. Formaliser la clarification TVA dans une version contrôlée d'EXT06 ou un addendum de conception lié, en conservant la clarification PO du 27/11 comme source d'autorité.
5. Conserver les versions historiques et leurs empreintes ; ne jamais écraser une source historique.

## 6. État de clôture

- La clarification TVA PO du 27/11 est identifiée comme prévalant sur les anciens textes « aucun taux par défaut » pour le préremplissage opérationnel ; R44 reste ouvert.
- EXT02 v1.0.6 contient des compléments substantiels absents du fichier v1.0 publié.
- EXT03 v1.1 d'archive ne peut pas remplacer sans comparaison la copie GitHub qui contient déjà les arbitrages D37/D40 actualisés.
- EXT04 d'archive ne remplace pas la copie GitHub enrichie par l'option B.
- EXT05 v1.0.7 et EXT06 v1.1.6 nécessitent une réconciliation contrôlée avant promotion.
- Les sources plus récentes ne sont pas déclarées publiées individuellement dans GitHub.
- PR-0 STOCK : NON VALIDÉ ; aucune modification de code, test, build, migration, DEMO/service, nettoyage ou réparation système n'a été effectuée.

---
**Fin de l'audit documentaire global v0.52.**
