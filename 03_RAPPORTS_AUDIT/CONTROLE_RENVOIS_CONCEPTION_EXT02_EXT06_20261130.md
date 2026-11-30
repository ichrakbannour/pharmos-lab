# PHARM'OS — Contrôle des renvois et de la hiérarchie documentaire conception / EXT02–EXT06

**Date :** 30/11/2026  
**Dépôt contrôlé :** `ichrakbannour/pharmos-lab`, branche `main`  
**Nature :** contrôle documentaire de cohérence et de renvois ; aucune modification des sources métier, aucun arbitrage, aucun test technique.

## 1. Conclusion

Aucune contradiction métier nouvelle n'a été démontrée sur les règles transversales majeures examinées lorsque les addenda et la matrice PO v1.3.5 sont lus ensemble. En revanche, le dépôt conserve des **renvois de base obsolètes**, des **documents historiques encore visibles sans signalétique assez forte** et une **hiérarchie de lecture qui dépend de la connaissance des addenda**.

Le risque principal n'est donc pas une règle PO inconnue : c'est qu'un lecteur ouvre un document ancien ou un lien de conception embarqué dans EXT04/EXT05/EXT06 et lui attribue à tort une autorité actuelle.

## 2. Constats vérifiés

### C1 — EXT04 et EXT05 renvoient toujours au dossier maître v1.1 (à corriger éditorialement)

- EXT04, en-tête §1, désigne explicitement `../01_CONCEPTION/CONCEPTION_PHARMOS_v1 (1).md` v1.1 comme dossier principal et base de conception.
- EXT05, en-tête, fait de même.
- Or le README de `01_CONCEPTION` identifie le dossier consolidé v1.2.1 comme version actuellement copiée et utilisée pour la lecture courante ; la v1.1 est conservée comme historique.
- EXT02 renvoie déjà à v1.2.1. EXT03 décrit ses changements comme devant être reportés au dossier principal après validation, sans alignement homogène des renvois.

**Qualification :** défaut documentaire confirmé, pas contradiction métier.  
**Risque :** EXT04/EXT05 peuvent être lues comme dépendant de l'ancienne conception v1.1 et leurs références (§, modèle de données, modules) interprétées sur une mauvaise base.  
**Correction recommandée :** remplacer uniquement les mentions de « base de conception/dossier principal » des en-têtes par un renvoi vers v1.2.1 comme dossier consolidé courant, tout en indiquant que les références internes historiques à v1.1 restent celles de la source d'origine et que les addenda/matrice PO prévalent. Ne pas réécrire les références historiques internes en masse.

### C2 — Le dossier v1.2.1 contient des états historiques corrigés par addenda

- Le §9.3 de v1.2.1 contient encore la formulation historique sur le tiers payant et un conflit avec D6/D37.
- L'addendum conception du 28/11 précise expressément que cette ligne est historique et obsolète : D6/D37/D44 sont arbitrées, option B retenue, CNAM/mutuelles exclues de la V1, activation future soumise à vérification officielle et décision PO distincte.
- L'addendum EXT04 du 29/11 précise que les écrans, tableaux et workflows historiques de tiers payant sont des modèles de cible et ne rendent aucun flux CNAM/mutuelle activable en V1.
- Le header d'EXT04 rappelle déjà l'option B, mais le document contient encore des écrans et parcours génériques T1–T14/W1–W11.

**Qualification :** divergence apparente neutralisée par addenda explicites ; signalétique locale perfectible.  
**Règle de lecture :** matrice PO v1.3.5 + INC-06 option B + addenda conception/EXT04 prévalent. Aucun flux CNAM/mutuelle V1.

### C3 — EXT06 : deux copies de générations différentes, avec un addendum de réconciliation indispensable

- `EXT06_CATALOGUE_GOUVERNANCE_FINANCE_v1.1.md` est une copie de 1 490 lignes, dont l'en-tête porte encore la base dossier v1.1 et le statut de revue du 03/11.
- `EXT06_CATALOGUE_GOUVERNANCE_FINANCE (1).md` est la copie courante intégrée sélectivement, 1 223 lignes, avec les précisions PO v1.3.5 et TVA du 27/11 dans son en-tête.
- L'addendum du 29/11 rapproche la source d'archive v1.1.6 (1 711 lignes) de cette copie et explicite les règles D72–D86 à préserver.
- Cet addendum confirme notamment : D72 gouvernance de plateforme sans accès métier par défaut ; D73 validation distante strictement encadrée ; D74 octroi individuel explicite ; D77 rôle **et** permissions effectives ; D78 registre minimal sans dossier clinique ; D79 `analytics.margin.read` ; D80 écritures validées immuables et correction par contre-passation ; D83 plan comptable indicatif sans approbation préalable obligatoire ; D85 confirmation humaine.

**Qualification :** hiérarchie clarifiée par addendum, mais risque de sélection de la mauvaise copie.  
**Correction recommandée :** dans le README EXT06, marquer explicitement v1.1 comme copie historique de revue et `(1)` comme copie courante réconciliée, l'addendum étant obligatoire pour les détails source v1.1.6 absents de la copie. Ne pas supprimer/renommer les fichiers historiques sans autorisation et stratégie de liens.

### C4 — EXT03 : en-tête v1.0, décisions postérieures correctement propagées

- Le fichier principal EXT03 porte « Version 1.0 (proposition) ».
- Son en-tête reflète néanmoins la matrice v1.3.5 : D27–D36 et D38–D39 proposées ; D37/D40 arbitrées ; D40 = deux jours comptables par défaut, sans avance ; option B pour D37.
- Un addendum distinct traite la provenance de la source EXT03 v1.1 et la réconciliation PO.
  
**Qualification :** version du fichier publié et version de la source de référence à distinguer ; pas de contradiction fonctionnelle identifiée.  
**Correction recommandée :** garder le numéro de version source, mais ajouter dans le README une mention visible « copie publiée issue de la v1.0 ; source v1.1 et addendum de réconciliation à consulter ».

### C5 — TVA : ancien modèle EXT06 v1.1 et règle PO courante ne doivent pas être confondus

- La copie EXT06 v1.1 conserve un modèle antérieur de catégories fiscales historisées et la suppression du champ produit `tva_bp`.
- La copie EXT06 courante (1) intègre la clarification PO du 27/11 : champ présent dès l'origine, prérempli à 7 %, modifiable par produit par le titulaire, 0 % admis, historisation et taux figé sur la vente ; R44 demeure ouvert pour les exceptions légales.
- La clarification PO TVA est publiée séparément et précise qu'elle ne crée pas D87.

**Qualification :** divergence de générations résolue dans la copie courante et par la clarification PO ; l'ancienne copie ne doit pas servir de référence fonctionnelle actuelle.

### C6 — Gouvernance des permissions : cohérence de principe, une ambiguïté déjà identifiée reste à neutraliser

- EXT02 décrit le calcul des droits effectifs et précise que les permissions réservées à un octroi individuel ne sont jamais accordées via `role_permissions`.
- EXT05 applique D74 à `stock.return.decide`, octroi individuel explicite, sans héritage de rôle.
- L'audit transversal du 30/11 a déjà identifié la matrice indicative d'EXT05 §5.2 qui peut être comprise comme activant des permissions de retour/annulation par rôle alors que les statuts correspondants ne sont pas arbitrés.
- Les permissions `finance.operations.correct` et `cash.accounting_day.close` restent des propositions et ne doivent pas être créées ni traitées comme actives.

**Qualification :** réserve connue, non résolue par le présent contrôle.  
**Action éditoriale recommandée :** conserver l'étiquette « matrice indicative proposée — non arbitrée et non activée » au-dessus du tableau EXT05 §5.2, conformément au contrôle transversal déjà publié. Aucun changement de droit.

## 3. Hiérarchie de lecture à appliquer

1. Décisions PO datées et clarifications PO explicites.
2. Matrice D1–D86 v1.3.5 pour le statut courant des décisions.
3. Addenda de réconciliation datés EXT02–EXT06 et addenda de conception ; ils corrigent la lecture des documents historiques sans les réécrire.
4. Copies courantes des extensions publiées dans `02_EXTENSIONS`.
5. Dossier consolidé v1.2.1, sous réserve de ses addenda.
6. Copies v1.1, v1.0 et tableaux historiques : provenance et contexte seulement, jamais autorité contre une décision PO ultérieure.

Les points réglementaires R1–R55 demeurent ouverts ; les validations externes VEF-01 à VEF-13 demeurent non obtenues. Aucun état de validation technique ne découle de ce contrôle.

## 4. Actions documentaires proposées (sans arbitrage PO)

| ID | Action | Autorité requise | État |
|---|---|---|---|
| DOC-XR-01 | Corriger les renvois de base des en-têtes EXT04/EXT05 vers v1.2.1, avec note de conservation des références historiques v1.1 | Éditoriale | **RÉALISÉ** — en-têtes EXT04/EXT05 mis à jour sans réécriture des références internes historiques |
| DOC-XR-02 | Clarifier dans README EXT06 le statut historique de v1.1 et la copie courante (1) | Éditoriale | **RÉALISÉ** — README EXTENSIONS précise la copie courante et le statut historique de v1.1 |
| DOC-XR-03 | Signaler dans README EXT03 que la copie publiée est v1.0 et que la source v1.1/addendum est la base de réconciliation | Éditoriale | **RÉALISÉ** — README EXTENSIONS précise v1.0 publiée et source v1.1/addendum |
| DOC-XR-04 | Renforcer la signalétique locale du §9.3 v1.2.1 et des tableaux/workflows EXT04 exclus de V1 | Éditoriale | **PARTIELLEMENT RÉALISÉ** — README conception rappelle l'addendum option B ; EXT04 §5.2 signale désormais sa matrice comme historique, non arbitrée et non activée. Le §9.3 source reste conservé sans réécriture ; l'addendum demeure le correctif de lecture faisant foi |
| DOC-XR-05 | Marquer EXT05 §5.2 comme matrice indicative non activée | Éditoriale, sans changement de droits | **RÉALISÉ** — avertissement ajouté ; aucun droit ni rôle créé ou modifié |

## 5. Limites

- Contrôle documentaire des fichiers actuellement publiés et des addenda identifiés ; il ne constitue pas une comparaison octet par octet de toutes les archives.
- Aucun fichier métier source n'a été réécrit dans le cadre de ce contrôle.
- Aucun code, schéma, migration, test, build, déploiement ou environnement DEMO n'a été touché.
- Aucun point R, PD, ARB, PT, HAR, QPF ou VEF n'est fermé par ce rapport.


## 6. Exécution éditoriale du 30/11/2026

Les DOC-XR-01, DOC-XR-02, DOC-XR-03 et DOC-XR-05 sont réalisés. DOC-XR-04 est partiel : le README de conception rappelle la priorité de l'addendum option B et EXT04 §5.2 est neutralisé comme matrice historique non activée ; la ligne source historique du §9.3 de v1.2.1 reste inchangée pour préserver la provenance. Les en-têtes d'EXT04, EXT05 et de la copie courante EXT06 désignent désormais v1.2.1 comme base courante, tout en conservant les références v1.1 comme repères historiques. Les README conception/extensions exposent la hiérarchie des versions. La numérotation §5.2 a été préservée afin de ne pas casser les renvois internes. Aucune permission, convention, décision ou fonctionnalité n'a été activée.


## 7. Contrôle ciblé des liens internes (30/11/2026)

Huit fichiers touchés par les corrections (README conception, README extensions, EXT04, EXT05, EXT06 courante, rapport de contrôle, README audits et tableau de pilotage) ont fait l'objet d'un contrôle des liens Markdown relatifs. Les chemins ont été normalisés et les sous-répertoires d'archives vérifiés séparément.

**Résultat : aucun lien interne cassé confirmé dans le périmètre contrôlé.** Un lien vers la matrice archivée v1.2.1, initialement signalé par le contrôle automatique, a été vérifié dans le sous-répertoire réel et existe. Les références EXT06 contenant des parenthèses dans le nom du fichier sont des liens Markdown équilibrés ; les marqueurs `${dossier}` figurant dans le tableau de pilotage sont des modèles littéraux, pas des destinations de navigation. Ce contrôle ciblé ne vaut pas audit exhaustif de tous les liens des 155+ fichiers du dépôt.


## 8. Clarifications éditoriales complémentaires — matrices EXT03 / EXT04 (30/11/2026)

Le contrôle direct des copies de consultation a révélé deux risques de lecture qui n'étaient pas neutralisés par les addenda existants :

- **EXT03 §5.2** portait encore le titre « Matrice par rôle (valeurs par défaut) » alors que le bloc D27–D43 de la matrice PO v1.3.6 ne compte que D37 et D40 arbitrées ; les autres décisions restent proposées ou à réexaminer. Le titre a été remplacé par « Matrice indicative proposée — non arbitrée et non activée » et une réserve précise a été ajoutée : les coches ne sont ni des droits effectifs, ni une configuration par défaut, ni une approbation PO.
- **EXT04 §5.2** comportait deux titres identiques successifs pour la même matrice indicative. Le doublon a été supprimé ; la réserve existante (matrice non arbitrée/non activée, D45–D58 proposées, CNAM/mutuelles exclues de V1) est conservée.

Le README EXTENSIONS indexe ces deux clarifications. Les changements sont éditoriaux : aucun code de permission, rôle, droit, décision D, point R, convention ou flux n'a été créé, activé ou modifié.

**Contrôle de limite :** les matrices EXT03/EXT04 demeurent des propositions de conception. Les statuts D37/D40 ne sont pas étendus aux autres lignes du bloc. Aucun test d'autorisation n'a été exécuté et aucune implémentation n'est affirmée.
