# PHARM'OS — Audit documentaire global v0.55

**Date :** 29/11/2026  
**Périmètre :** rapprochement de la clarification TVA PO du 27/11 avec le rapport P43.2 et le code source présents dans l'archive du 27/11 ; contrôle de traçabilité des permissions de correction/annulation au regard de la décision PO du 20/11.  
**Statut :** audit sur pièces d'archive ; aucun code exécuté ou modifié ; aucune nouvelle décision PO ; aucune validation technique actuelle.

## 1. Écart TVA majeur : périmètre de la règle 7 % dans le code P43.2

### 1.1 Décision PO applicable

La [clarification PO TVA du 27/11/2026](../04_DECISIONS_PO/CLARIFICATION_PO_TVA_20261127.md) est explicite :
- le champ TVA existe dès l'origine sur la fiche **de chaque produit** ;
- la valeur initialement préremplie est **7 %** ;
- l'ADMIN-PHARMACIEN titulaire peut modifier le taux **pour chaque produit** ;
- 0 % est admis explicitement et ne vaut pas absence ;
- historique par période d'effet, auteur et source justificative disponible ;
- taux appliqué figé sur chaque ligne de vente ;
- aucun autre rôle ne peut modifier le taux.

La clarification précise que cette règle fonctionnelle ne valide pas l'assujettissement fiscal réel de chaque catégorie ; **R44 reste ouvert**.

### 1.2 Comportement décrit par P43.2 et le code archivé

Le rapport source `RAPPORT_P43_2_TVA_PRIX_RESPONSIVE_PM2_v1.0.md` et les fichiers du code exporté décrivent un périmètre plus restreint :
- défaut 7 % uniquement pour les types `MEDICAMENT` et `PARAPHARMACIE` ;
- aucun préremplissage automatique pour les autres familles ;
- vente refusée avec `sales.vat_missing` jusqu'à saisie manuelle du taux par l'ADMIN ;
- interface TVA affichée uniquement pour `MEDICAMENT` et `PARAPHARMACIE`.

Les éléments source identifiés :
- `pharmos/src/sales/plan.ts` : commentaire « aucun taux par défaut hors médicaments / parapharmacie » ; absence de ligne dans `product_vat_rates` déclenche `sales.vat_missing`.
- `pharmos/src/sales/service.ts` : `defaultEligible` limité à `MEDICAMENT` et `PARAPHARMACIE`.
- `pharmos/tests/p43/tva_p432.test.ts` : cas de test « aucun taux pour un accessoire ».
- Rapport P43.2 §1.1, §3.1 et continuation P43.2-B : défaut et interface limités aux deux types.

### 1.3 Conclusion de concordance

**ÉCART DOCUMENTAIRE/FONCTIONNEL CONFIRMÉ ENTRE LA CLARIFICATION PO DU 27/11 ET LE COMPORTEMENT DÉCRIT PAR P43.2.**

La clarification du 27/11 est postérieure et plus récente. En l'absence d'une exception PO explicite par type, la règle « chaque produit » et « valeur initialement préremplie 7 % » prévaut sur la restriction historique MEDICAMENT/PARAPHARMACIE de P43.2.

Il faut donc, dans un mandat technique distinct :
1. rendre le champ présent et administrable sur chaque fiche produit ;
2. préremplir 7 % pour chaque nouveau produit, sans prétendre que le taux est légalement correct pour toutes les catégories ;
3. conserver la possibilité de modification par le seul titulaire, y compris à 0 % ;
4. garder l'historique et figer le taux appliqué sur chaque vente ;
5. examiner les produits existants des autres familles : ne pas leur appliquer silencieusement une valeur rétroactive sans règle de migration et de traçabilité ;
6. conserver R44 ouvert jusqu'à validation réglementaire/comptable.

**Aucune correction de code n'a été effectuée.** Ce rapport ne vaut pas autorisation de migration 0017, de migration ultérieure, de test, de build ou d'intervention DEMO.

## 2. P43.2 : statut des preuves rapportées

Le rapport P43.2 est absent du dépôt GitHub au moment de la recherche ; il est présent dans l'archive source. Il qualifie la mission de **PARTIELLE**.

Il rapporte notamment :
- migration additive 0017 créée et appliquée uniquement sur des bases jetables ;
- 15/15 tests du fichier `tva_p432.test.ts` ;
- suite complète : 975 tests, 968 réussis, 7 échecs (4 préexistants, 3 nouveaux attribués à P43.2) ;
- les 3 nouveaux échecs ont été corrigés après cette exécution, mais **la suite complète n'a pas été relancée après les corrections** ;
- dans la continuation P43.2-B, des éléments d'interface V1/V3 sont déclarés réalisés, mais l'interface reste limitée aux deux types MEDICAMENT/PARAPHARMACIE et certaines vérifications navigateur/responsive V3 ne sont pas faites.

Ces résultats sont des déclarations historiques du rapport source, non des tests rejoués dans cette mission. Ils ne constituent pas une preuve de conformité à la clarification PO du 27/11. La migration 0017 n'est pas réputée appliquée à la DEMO ou à une base réelle par ce rapport.

## 3. Correction/annulation : traçabilité de la décision PO du 20/11 face au code archivé

### 3.1 Règle PO confirmée

La [décision PO du 20/11/2026](../04_DECISIONS_PO/DECISION_PO_GOUVERNANCE_ADMIN_PHARMACIEN_TITULAIRE_20261120.md) établit :
- l'ADMIN titulaire peut corriger/annuler ses propres opérations sans approbation tierce ;
- un collaborateur peut corriger/annuler sa propre opération uniquement si la permission correspondante lui a été attribuée préalablement et explicitement ;
- correction et annulation sont des autorisations distinctes du droit d'exécuter ;
- l'action autorisée est immédiate, sans approbation transactionnelle supplémentaire ;
- portée et durée sont définies par l'ADMIN, et les actes restent traçables.

La décision maintient cependant comme points non tranchés les noms/découpages des permissions, la portée SELF/ALL, la durée/limites, ainsi que la compatibilité des permissions `sale.void.request`, `sale.void.execute` et `sale.void.approve`. Aucun D87 n'est créé.

### 3.2 Comportement présent dans l'archive source

Le rapport P42-B5 du 20/11 indique qu'à sa date :
- la permission dédiée de correction de vente n'existait pas ;
- des permissions `sale.void.*` existaient, mais le scope SELF n'était pas alimenté, donc la distinction effective propre/autrui n'était pas établie.

Le code et le rapport P43.2 présents dans l'archive du 27/11 décrivent ensuite :
- `sale.correct` pour corriger une vente ;
- `sale.return.execute` pour enregistrer un retour ;
- `sale.void.execute` pour annuler une vente ;
- `sale.void.request` et `sale.void.approve` non utilisés, aucun circuit demande/approbation ;
- une portée SELF utilisée dans des tests de permissions.

### 3.3 Conclusion de traçabilité

Une évolution technique est visible entre P42-B5 et P43.2. Toutefois, la décision PO du 20/11 conservée dans l'archive maintient expressément les noms et le découpage des permissions comme questions à confirmer. Aucune décision PO ultérieure, dans les pièces examinées, n'a été retrouvée pour clôturer explicitement ces questions.

**ÉCART DE TRAÇABILITÉ À LEVER :** le code P43.2 décrit des noms et des scopes précis alors que la décision PO disponible les laisse à confirmer. Cela ne prouve pas à lui seul qu'aucune autorisation ultérieure n'a existé ; cela signifie que la chaîne documentaire fournie ne contient pas la pièce qui l'établit.

Avant de présenter ces permissions comme arbitrées, il faut retrouver la décision PO correspondante ou obtenir une clarification PO formelle. Ne pas créer D87 et ne pas déduire une décision à partir du code ou des tests.

### 3.4 Commentaire de code supersédé

Le fichier archivé `pharmos/src/governance/authorize.ts` conserve encore dans son commentaire d'en-tête la formule « le droit d'exécuter n'est pas un droit d'approuver sa propre opération ». La décision PO du 20/11 §2 indique explicitement que cette formule est supersédée pour l'ADMIN titulaire et les collaborateurs autorisés, et signale le commentaire comme contradiction non corrigée.

Le présent audit confirme que le commentaire apparaît encore dans le snapshot source archivé. Aucune correction de code ou de commentaire n'a été faite ; elle exige un mandat technique distinct.

## 4. Hiérarchie de référence et suites

1. Clarification PO TVA du 27/11 : prévaut sur le comportement historique P43.2 limité à deux types.
2. Décision PO gouvernance du 20/11 : prévaut sur les commentaires et conceptions antérieures ; les questions de permissions qu'elle laisse ouvertes ne sont pas fermées par le code.
3. Matrice PO D1–D86 v1.3.5 et addenda postérieurs : inchangés ; aucun D87 créé.
4. Rapport P43.2 et code exporté : sources historiques à comparer, pas preuves de conformité à la décision du 27/11.

Actions documentaires :
- conserver le rapport P43.2 et P42-B5 comme sources d'archive à publier individuellement après contrôle de provenance ;
- maintenir l'écart TVA « tous produits » vs défaut limité à MEDICAMENT/PARAPHARMACIE ;
- maintenir le point ouvert de traçabilité des permissions de correction/annulation ;
- ne modifier aucun code, migration ou environnement sans mandat technique explicite.

## 5. État de clôture

- Clarification TVA PO : règle pour chaque produit, 7 % prérempli ; R44 reste ouvert.
- Code P43.2 archivé : défaut limité à MEDICAMENT/PARAPHARMACIE ; écart confirmé.
- P43.2 : rapport de mission partielle, suite complète non relancée après les corrections rapportées.
- Correction/annulation : code P43.2 plus avancé que le constat P42-B5, mais décision de permission/scope correspondante non retrouvée dans les pièces examinées.
- Commentaire supersédé dans `authorize.ts` encore présent dans le snapshot source.
- Aucun code, test, build, migration, DEMO/service, nettoyage ou réparation système n'a été modifié ou exécuté par cet audit.
- PR-0 STOCK : NON VALIDÉ ; phase 2 SUSPENDUE ; migration 0022 NON CRÉÉE.

---
**Fin de l'audit documentaire global v0.55.**
